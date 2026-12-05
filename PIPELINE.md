# Pipeline CI/CD — `entradasya-orders`

Archivo: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

## Vista general

```
  build ─▶ codeql ─▶ code-scan ─▶ dockerfile-scan ─▶ docker-build ─▶ image-scan ─▶ docker-image ─▶ release
                     (Semgrep)    (Terrascan/Tenable)                  (Grype)       (solo push)    (solo main)
```

Las etapas de seguridad (`code-scan`, `dockerfile-scan`, `image-scan`) bloquean el pipeline: si
encuentran un problema, la imagen no se construye o no se publica en GHCR.

| | PR | push `develop` | push `main` |
|---|:-:|:-:|:-:|
| Install, lint, typecheck, audit | ✅ | ✅ | ✅ |
| Unit tests + coverage ≥ 85 % | ✅ | ✅ | ✅ |
| CodeQL | ✅ | ✅ | ✅ |
| Semgrep, Terrascan (Tenable), build de imagen + Grype | ✅ | ✅ | ✅ |
| Artifacts (`.tgz` + reportes) | ✅ | ✅ | ✅ |
| Imagen Docker | – | `dev`, `dev-<sha>` | `<versión>`, `latest`, `sha-<sha>` |
| GitHub Release | – | – | ✅ (si la versión es nueva) |
| Despliegue | – | pendiente | pendiente |

---

## Configuración general

### Cuándo se ejecuta (`ci.yml:3-7`)

```yaml
on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]
```

Se dispara con un push a `develop` o `main`, y con los PR que apuntan a esas ramas.

### Concurrencia (`ci.yml:9-12`)

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

En un PR, si llega un push nuevo, se cancela la ejecución anterior. En `develop` y `main` cada ejecución termina, para no cortar la publicación de una imagen o un release.

### Permisos mínimos (`ci.yml:14-15`)

```yaml
permissions:
  contents: read
```

Por defecto todos los jobs solo pueden leer. Cada job pide por separado los permisos de escritura que necesita.

---

## Job 1: `build` (siempre)

### 1. Preparar el entorno (`ci.yml:32-39`)

```yaml
- uses: actions/checkout@v4
- uses: pnpm/action-setup@v4   # usa la versión de "packageManager" en package.json
- uses: actions/setup-node@v4
  with:
    node-version: ${{ env.NODE_VERSION }}
    cache: pnpm
```

Descarga el código, instala la misma versión de pnpm del proyecto (12.11.2) y Node 22. Guarda las dependencias en caché para que las siguientes ejecuciones sean más rápidas.

### 2. Instalar dependencias (`ci.yml:41-42`)

```yaml
run: pnpm install --frozen-lockfile
```

Instala exactamente lo que dice `pnpm-lock.yaml`. Si el lockfile no coincide con `package.json`, falla.

### 3. Lint y typecheck (`ci.yml:44-48`)

```yaml
run: pnpm lint
run: pnpm typecheck
```

ESLint revisa el estilo y los errores comunes (`eslint.config.js`). TypeScript revisa los tipos sin compilar.

### 4. Auditoría de seguridad (`ci.yml:50-51`)

```yaml
run: pnpm audit --prod --audit-level critical
```

Busca vulnerabilidades conocidas en las dependencias de producción y bloquea solo las **críticas**.

> Pendiente conocido: vulnerabilidad alta GHSA-mrhx-c7xc-m3w5 en `zod` 3.x. Se corrige migrando a zod ≥ 4.6.6.

### 5. Unit tests y coverage (`ci.yml:53-54`)

```yaml
run: pnpm test:coverage
```

Ejecuta los unit tests de `tests/unit/` con mocks: sin base de datos ni red. El umbral está en `vitest.config.ts`:

```ts
thresholds: { lines: 85, statements: 85, functions: 85, branches: 85 },
```

Si alguna métrica baja del 85 %, el pipeline falla.

### 6. Resumen de cobertura (`ci.yml:56-63`)

```yaml
if: always() && hashFiles('coverage/coverage-summary.json') != ''
run: |
  node -e "..." >> "$GITHUB_STEP_SUMMARY"
```

Escribe una tabla con los porcentajes en la página de la ejecución. Se ejecuta aunque los tests fallen.

### 7. Build (`ci.yml:65-66`)

```yaml
run: pnpm build
```

Compila TypeScript a `dist/`.

### 8. Empaquetar el artifact (`ci.yml:68-77`)

```bash
VERSION=$(node -p "require('./package.json').version")
PACKAGE="orders-${VERSION}-${GITHUB_SHA::7}.tgz"
cp -r dist migrations scripts package.json pnpm-lock.yaml pnpm-workspace.yaml .package/
tar -czf "$PACKAGE" -C .package .
echo "version=$VERSION" >> "$GITHUB_OUTPUT"
echo "package=$PACKAGE" >> "$GITHUB_OUTPUT"
```

Arma el artifact principal, por ejemplo `orders-0.1.0-3f08133.tgz`. También deja la versión y el nombre del paquete disponibles para los jobs siguientes (`outputs`, `ci.yml:28-30`).

Para ejecutarlo: `pnpm install --prod --frozen-lockfile && node dist/server.js`.

### 9. Subir los artifacts (`ci.yml:79-96`)

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: app-package          # el .tgz, se guarda 30 días
...
- if: always()
  uses: actions/upload-artifact@v4
  with:
    name: test-reports         # coverage/ y reports/junit.xml, 14 días
```

Se descargan en **Actions → ejecución → Artifacts**.

---

## Job 2: `codeql` (siempre, después de `build`)

### Permisos (`ci.yml:105-109`)

```yaml
needs: build
permissions:
  contents: read
  security-events: write   # subir los resultados a Code scanning
  actions: read
```

### Análisis (`ci.yml:113-126`)

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    build-mode: none
    queries: security-and-quality
    config: |
      paths:
        - src
- uses: github/codeql-action/analyze@v4
  with:
    category: /language:javascript-typescript
    output: sarif-results
```

Analiza `src/` buscando problemas de seguridad y de calidad. Los resultados aparecen en **Security → Code scanning**. No necesita cuentas ni secrets.

### Gate (`ci.yml:128-144`)

```js
const errors = count('error');
console.log('Hallazgos -> error:', errors, '| warning:', count('warning'), '| note:', count('note'));
...
if (errors > 0) process.exit(1);
```

Lee los resultados (SARIF) y hace fallar el job si hay hallazgos de nivel **error**, marcando cada uno en su archivo y línea. Los de nivel warning o note solo se informan.

---

## Job 3: `docker-image` (solo push a `develop` / `main`)

### Condiciones y permisos (`ci.yml:152-156`)

```yaml
needs: [build, codeql]
if: github.event_name == 'push'
permissions:
  contents: read
  packages: write
```

Solo corre si los tests y CodeQL pasaron, y nunca en un PR.

### Login a GHCR (`ci.yml:162-166`)

```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

Entra al registro de imágenes de GitHub con el token automático, sin configurar nada.

### Tags según la rama (`ci.yml:173-178`)

```yaml
type=raw,value=dev,enable=${{ github.ref == 'refs/heads/develop' }}
type=sha,prefix=dev-,enable=${{ github.ref == 'refs/heads/develop' }}
type=raw,value=${{ needs.build.outputs.version }},enable=${{ github.ref == 'refs/heads/main' }}
type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
type=sha,prefix=sha-,enable=${{ github.ref == 'refs/heads/main' }}
```

| Rama | Tags |
|---|---|
| `develop` | `dev`, `dev-3f08133` |
| `main` | `0.1.0`, `latest`, `sha-3f08133` |

Imagen: `ghcr.io/jalter-ego/entradasya-orders`

### Build y push (`ci.yml:180-190`)

```yaml
- uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    cache-from: type=gha
    cache-to: type=gha,mode=max
    provenance: mode=max
    sbom: true
```

Construye la imagen con el `Dockerfile` (varias etapas, Node 22 Alpine, usuario sin permisos de root, healthcheck contra `/health`) y la publica. Reutiliza capas en caché y adjunta su procedencia (provenance) y la lista de componentes (SBOM).

---

## Job 4: `release` (solo push a `main`)

### Condiciones (`ci.yml:207-213`)

```yaml
needs: [build, docker-image]
if: github.event_name == 'push' && github.ref == 'refs/heads/main'
permissions:
  contents: write
env:
  TAG: v${{ needs.build.outputs.version }}
```

### ¿La versión ya existe? (`ci.yml:218-223`)

```bash
if gh release view "$TAG" --repo "$GITHUB_REPOSITORY" > /dev/null 2>&1; then
  echo "exists=true" >> "$GITHUB_OUTPUT"
```

Si `v0.1.0` ya existe, no crea otro release y avisa que hay que subir la versión.

### Crear el release (`ci.yml:234-238`)

```bash
gh release create "$TAG" "${{ needs.build.outputs.package }}" \
  --target "$GITHUB_SHA" --title "$TAG" --generate-notes
```

Crea el tag y el GitHub Release con el `.tgz` adjunto y notas generadas a partir de los commits.

**Publicar una versión nueva:** subir `version` en `package.json` (`pnpm version minor --no-git-tag-version`) en el PR hacia `main`.

> Todavía no corrió: la rama `main` no existe hasta que el dueño del repo renombre `master`.

---

## Despliegue

**Pendiente hasta nuevo aviso.** Las opciones a evaluar están en [`plan.md` §10](plan.md).

---

## Preguntas frecuentes

### ¿Se ejecuta automáticamente cuando alguien hace push?

**Sí.** El archivo `ci.yml` está dentro del repo, así que lo tiene cualquiera que haga push a `develop` (o a `main`), desde cualquier computadora. Nadie tiene que instalar ni configurar nada.

- **GitHub usa el `ci.yml` del commit que llega.** Una rama vieja, creada antes de que existiera el archivo, no lo dispara. En cuanto esa rama se mezcla en `develop`, el archivo ya está y el pipeline corre.
- **Solo se dispara con push o PR a `develop` y `main`.** Un push a `feature/x` no lo dispara; un PR de `feature/x` hacia `develop` sí lo dispara, sin publicar imagen.
- **`master` no lo dispara**, porque no está en la lista de ramas.
- **Personas sin acceso al repo** (que hacen fork y PR): GitHub pide que alguien con permisos apruebe la primera ejecución. Además, su ejecución tiene un token de solo lectura, así que no puede publicar nada.

### ¿Cualquier colaborador puede modificar el pipeline?

**Sí.** Cualquiera con permiso de escritura (push) puede editar `.github/workflows/ci.yml`, y su versión modificada corre en ese mismo push. Por ejemplo, podría quitar el paso de tests o bajar la cobertura mínima, y la imagen se publicaría igual.

Las protecciones que lo evitan necesitan **admin** del repo:

- **Protección de rama o rulesets** en `develop` y `main`: obligar a pasar por PR con aprobación y exigir que `build` y `CodeQL` estén en verde para hacer merge.
- **CODEOWNERS:** un archivo `.github/CODEOWNERS` con la línea `/.github/workflows/ @Jalter-ego` hace que cualquier cambio al pipeline necesite la aprobación del dueño. Solo tiene efecto si está activada la protección de rama con "Require review from Code Owners".

Sin esas protecciones, lo único que queda es un acuerdo del equipo: los cambios al pipeline entran por PR y alguien los revisa. Lo que sí está protegido sin configurar nada es que alguien externo, con un PR desde un fork, no puede publicar imágenes ni releases.

### ¿Hay que configurar algo en GitHub?

No. CodeQL, GHCR y el release usan el `GITHUB_TOKEN` que GitHub crea en cada ejecución.

Dos detalles:
- GHCR normalmente crea la imagen como **privada**. Para que cualquiera la descargue, se cambia en *Packages → entradasya-orders → Package settings*.
- Si el dueño del repo restringe los permisos de Actions, el push de la imagen o el release podrían fallar.

---

## Comandos locales equivalentes

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm audit --prod --audit-level critical
pnpm test:coverage
pnpm build
docker build -t entradasya-orders .
```

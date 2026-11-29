# .github

Configuración compartida de la organización Waypoint Studio.

- `profile/README.md`: perfil público de la organización.
- `.github/ISSUE_TEMPLATE` y `pull_request_template.md`: plantillas por defecto para todos los repos.
- `CONTRIBUTING.md` y `SECURITY.md`: políticas por defecto.

## Workflows reutilizables

### `node-ci.yml`

Auditoría de dependencias de producción (`pnpm audit`, falla desde `high`), format, lint, typecheck, tests con cobertura, e2e opcional, build y SonarCloud opcional. `audit-level: ''` omite la auditoría.

```yaml
jobs:
  ci:
    uses: Waypoint-Studio/.github/.github/workflows/node-ci.yml@main
    with:
      run-e2e: true
      sonar: false
    secrets: inherit
```

### `docker-publish.yml`

Build y push de la imagen a GHCR con tags `sha`, `latest` y semver, más SBOM y procedencia SLSA (`mode=max`) adjuntos a la imagen. `version` agrega un tag con la versión de un release.

```yaml
jobs:
  docker:
    permissions:
      contents: read
      packages: write
    uses: Waypoint-Studio/.github/.github/workflows/docker-publish.yml@main
    secrets: inherit
```

### `release.yml`

Versionado con [release-please](https://github.com/googleapis/release-please): a partir de los Conventional Commits mantiene un PR con la próxima versión y el `CHANGELOG.md`; al hacer merge crea el tag `vX.Y.Z` y el release. Requiere `release-please-config.json` y `.release-please-manifest.json` en el repo, y que la organización permita a GitHub Actions crear pull requests.

```yaml
jobs:
  release:
    if: github.event_name == 'push'
    permissions:
      contents: write
      pull-requests: write
    uses: Waypoint-Studio/.github/.github/workflows/release.yml@main
```

Salidas: `release-created` y `version`, para publicar la imagen con esa versión.

### `deploy-ssh.yml`

Despliega una app en el droplet por SSH ejecutando `scripts/deploy.sh` del repo `infra`. Por defecto usa el tag `sha-<commit>` que publica `docker-publish.yml`.

```yaml
jobs:
  deploy:
    needs: docker
    uses: Waypoint-Studio/.github/.github/workflows/deploy-ssh.yml@main
    with:
      app: mi-app
    secrets: inherit
```

Secretos en el repo de la app: `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` y `DEPLOY_KNOWN_HOSTS` (salida de `ssh-keyscan <host>`).

## Seguridad de los workflows

- Las acciones de terceros se fijan al SHA completo del commit con la versión en comentario (`uses: owner/action@<sha> # vX.Y.Z`). Es la única forma de usar una versión inmutable. Una prueba en `org-admin` falla si alguna queda sin fijar.
- Cada workflow declara solo los permisos que necesita y el checkout no deja credenciales en el runner (`persist-credentials: false`).
- Los repos de la organización llaman a estos workflows con `@main` a propósito: así cada mejora llega a todos sin tocar cada repo.
- Para actualizar las acciones: buscar la última versión de cada una, reemplazar SHA y comentario, y abrir PR en `org-admin`.

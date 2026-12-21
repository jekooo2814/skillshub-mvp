# SkillsHub MVP

[![CI](https://img.shields.io/github/actions/workflow/status/zarzmra/skillshub-mvp/ci.yml?branch=main)](https://github.com/zarzmra/skillshub-mvp/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE) [![Version](https://img.shields.io/badge/version-0.1.0-black.svg)](CHANGELOG.md)

**Demo:** https://zarzmra.github.io/skillshub-mvp/demo/

MVP de 12 días para un registro open-source de skills/MCP con hosted control plane.

## Piezas

- `apps/web`: UI Next.js.
- `apps/api`: API REST con Fastify.
- `apps/worker`: jobs y moderación.
- `packages/cli`: CLI de instalación, fork y publicación.
- `packages/core`: manifiesto, firma y verificación.
- `infra`: Docker y despliegue.

## Desarrollo

```bash
pnpm install
pnpm dev
pnpm build
pnpm typecheck
pnpm test
```

## Ejemplos de la CLI

Con el servidor local en marcha, instala una skill en `./skills`, crea un manifiesto derivado en `./my-skill` y envía ese directorio a publicación con otro nombre en el registro local.

```bash
pnpm skillshub install agentic-awesome-skills --workspace demo --dir ./skills
pnpm skillshub fork agentic-awesome-skills --out ./my-skill
pnpm skillshub publish ./my-skill --name my-skill
```

Limitaciones actuales del MVP:

- `install` solo escribe el manifiesto (`skillshub.json`) y, si el manifiesto declara `entry`, un `README.md` generado con el nombre y la descripción del manifiesto; no descarga el contenido del `entry` ni el resto de archivos de la skill.
- `fork` solo escribe el manifiesto derivado (`skillshub.json`) en el directorio destino; no copia el contenido de la skill original.
- `publish` no completa la publicación: la skill queda en estado `pending` hasta que un maintainer la apruebe, aunque la CLI imprima `Published ...`.

Para consultar todos los comandos y opciones disponibles, ejecuta `pnpm skillshub --help`.

## Despliegue

- **Vercel:** https://skillshub-mvp.vercel.app — landing y página de la demo en vivo (hosting gratuito de la UI).
- **Render:** API desplegada en el plan gratuito de Render. Como el plan gratuito se apaga por inactividad, la primera petición puede tardar unos segundos mientras arranca.
- **Neon:** PostgreSQL serverless en el plan gratuito para la base de datos de producción.

## Sponsors

El plan gratuito es lo que hace posible que SkillsHub funcione sin coste. Si tu empresa quiere patrocinar el alojamiento o aparecer en la página principal, abre un issue en el repo.

```mermaid
flowchart LR
    Autor -->|publica y firma| SkillsHub
    SkillsHub -->|aprobación de maintainer| Registro
    Registro -->|instala| Usuario
```

## Gratis para la comunidad

SkillsHub está pensado para ser gratuito: el registro, la instalación y el fork de skills no cuestan nada. El hosting de la demo usa planes gratuitos para que cualquiera pueda probarla sin pagar.

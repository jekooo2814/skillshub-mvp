# SkillsHub MVP

[![CI](https://img.shields.io/github/actions/workflow/status/zarzmra/skillshub-mvp/ci.yml?branch=main)](https://github.com/zarzmra/skillshub-mvp/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE) [![Version](https://img.shields.io/badge/version-0.1.0-black.svg)](CHANGELOG.md)

**Demo:** https://zarzmra.github.io/skillshub-mvp/demo/

MVP de 12 días para un registro open-source de skills/MCP con hosted control plane.

## Piezas

- `packages/control-plane`: API, cola de moderación y aprobación de maintainers.
- `packages/cli`: instalación, fork y publicación de skills.
- `packages/core`: manifiesto, firma y verificación.
- `apps/web`: UI.
- `apps/worker`: jobs de moderación.

## Ejecutar

```bash
npm ci
npm run build
npm run dev
npm test
```

## Ejemplos de la CLI

Con el servidor local en marcha, instala una skill en `./skills`, crea un manifiesto derivado en `./my-skill` y envía ese directorio a publicación con otro nombre en el registro local.

```bash
npm run dev:cli -- install agentic-awesome-skills --workspace demo --dir ./skills
npm run dev:cli -- fork agentic-awesome-skills --out ./my-skill
npm run dev:cli -- publish ./my-skill --name my-skill
```

Limitaciones actuales del MVP:

- `install` solo escribe el manifiesto (`skillshub.json`) y, si el manifiesto declara `entry`, un `README.md` generado con el nombre y la descripción del manifiesto; no descarga el contenido del `entry` ni el resto de archivos de la skill.
- `fork` solo escribe el manifiesto derivado (`skillshub.json`) en el directorio destino; no copia el contenido de la skill original.
- `publish` no completa la publicación: la skill queda en estado `pending` hasta que un maintainer la apruebe, aunque la CLI imprima `Published ...`.

Para consultar todos los comandos y opciones disponibles, añade `--help` al comando.

## Despliegue de un paso

```bash
docker compose up --build
```

Esto levanta la API, el worker y la base de datos para probar el MVP en local sin configurar cada pieza por separado.

## Sponsors / Support

SkillsHub es open source. Puedes apoyar el proyecto a través de GitHub Sponsors o abriendo un issue con ideas, errores o propuestas de skills para el registro.

```mermaid
flowchart LR
    Usuario --> CLI
    CLI --> ControlPlane["Control plane"]
    ControlPlane --> Cola["Cola de moderación"]
    Cola --> Maintainer["Aprobación de maintainer"]
    Maintainer --> Registro
```

## Gratis vs Pro

- **Gratis:** registro público, instalación y fork de skills.
- **Pro:** workspaces privados, aprobación prioritaria y soporte.

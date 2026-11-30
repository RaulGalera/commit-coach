# Commit Coach

Plugin para Claude Code que mejora tu flujo con Git. Genera mensajes de commit, README, changelog y descripciones de pull request a partir de tu código y tu historial reales.

## Skills

| Comando | Qué hace |
|---|---|
| `/commit-coach:commit` | Lee tu `git diff` y propone un mensaje en formato Conventional Commits. Si el cambio mezcla cosas, sugiere dividirlo en varios commits. |
| `/commit-coach:readme` | Analiza el proyecto y genera un README profesional con instalación, uso y estructura. |
| `/commit-coach:changelog` | Crea un `CHANGELOG.md` agrupado por tipo a partir del historial de commits. |
| `/commit-coach:pr` | Redacta título y descripción de un pull request, con pasos para probarlo. |

## Instalación

Desde Claude Code, añade este repositorio como marketplace o instala el plugin desde una carpeta local:

```bash
claude --plugin-dir ./commit-coach
```

## Estructura

```
commit-coach/
├── .claude-plugin/plugin.json
├── skills/
│   ├── commit/SKILL.md
│   ├── readme/SKILL.md
│   ├── changelog/SKILL.md
│   └── pr/SKILL.md
├── README.md
└── LICENSE
```

## Principios

- Solo describe cambios que existen en el diff. No inventa nada.
- Siempre pide confirmación antes de hacer commit, sobrescribir archivos o abrir un PR.
- Sin firmas ni coautores añadidos automáticamente.

## Licencia

MIT

---
name: readme
description: Genera o mejora el README.md de un proyecto analizando su estructura real. Úsala cuando el usuario pida un README o documentar su repositorio.
---

# Commit Coach: README

1. Explora el proyecto: árbol de carpetas, `package.json`, `requirements.txt`, `pom.xml`, `Dockerfile`, scripts, etc.
2. Deduce qué hace el proyecto, con qué tecnologías y cómo se ejecuta. Lee el código principal si hace falta.
3. Genera un `README.md` con estas secciones (omite las que no apliquen):
   - Título y descripción en una frase
   - Características
   - Tecnologías
   - Requisitos
   - Instalación
   - Uso (con ejemplos de comandos reales)
   - Estructura del proyecto
   - Licencia

## Reglas
- Usa solo comandos que existan de verdad en el proyecto. No inventes scripts.
- Si falta información (capturas, URL de demo), deja un marcador `<!-- TODO: ... -->` en vez de inventarla.
- Si ya existe un README, muestra qué cambiarías y pide confirmación antes de sobrescribirlo.

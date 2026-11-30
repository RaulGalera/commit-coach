---
name: changelog
description: Crea o actualiza un CHANGELOG.md a partir del historial de commits. Úsala cuando el usuario pida un changelog o notas de versión.
---

# Commit Coach: changelog

1. Pregunta (o deduce con `git tag --list`) desde qué tag o commit generar el changelog.
2. Obtén los commits con `git log <desde>..HEAD --pretty=format:"%h %s"`.
3. Agrúpalos por tipo siguiendo el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/):

```
## [versión] - AAAA-MM-DD
### Añadido      (feat)
### Corregido    (fix)
### Cambiado     (refactor, perf)
### Documentación (docs)
```

## Reglas
- Reescribe cada entrada en lenguaje claro para el usuario final; no copies el mensaje tal cual si es críptico.
- Ignora commits de `chore`, `ci` y `style` salvo que afecten al usuario.
- Si los commits no siguen Conventional Commits, clasifícalos según su contenido.
- Escribe en `CHANGELOG.md` añadiendo la nueva versión arriba, sin borrar las anteriores.

---
name: pr
description: Redacta el título y la descripción de un pull request a partir de los cambios de la rama. Úsala cuando el usuario vaya a abrir un PR o pida su descripción.
---

# Commit Coach: pull request

1. Detecta la rama base (normalmente `main`) y ejecuta `git log <base>..HEAD --oneline` y `git diff <base>...HEAD --stat`.
2. Lee los cambios importantes para entender la intención real.
3. Genera:

```
Título: <tipo>: <resumen corto>

## Qué cambia
- ...

## Por qué
...

## Cómo probarlo
1. ...

## Notas
(riesgos, migraciones, capturas pendientes)
```

## Reglas
- Describe el propósito, no repitas la lista de archivos.
- Los pasos de "Cómo probarlo" deben ser concretos y ejecutables.
- No abras el PR automáticamente: muestra el texto y espera confirmación.
- No añadas firmas de herramientas ni coautores salvo que el usuario lo pida.

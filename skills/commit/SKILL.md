---
name: commit
description: Genera un mensaje de commit en formato Conventional Commits a partir del diff actual. Úsala cuando el usuario quiera hacer commit o pida un mensaje de commit.
---

# Commit Coach: mensaje de commit

1. Ejecuta `git status --short` y `git diff --staged`. Si no hay nada en staging, usa `git diff`.
2. Analiza **qué** cambió y **por qué**, no solo qué archivos tocó.
3. Si el diff mezcla cambios no relacionados (por ejemplo, una función nueva y un arreglo de estilos), propón dividirlo en varios commits y di qué archivos van en cada uno.
4. Redacta el mensaje con este formato:

```
<tipo>(<ámbito opcional>): <resumen en imperativo, máx. 72 caracteres>

<cuerpo opcional: el porqué del cambio, no el cómo>
```

Tipos permitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

## Reglas
- Resumen en imperativo y sin punto final ("añade login", no "añadido login.").
- No inventes cambios que no estén en el diff.
- Muestra el mensaje al usuario y **pregunta antes de ejecutar `git commit`**.
- No añadas líneas `Co-Authored-By` ni firmas de herramientas salvo que el usuario lo pida.

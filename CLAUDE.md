# DibuTec — notas para trabajar en el repositorio

Aplicación en español para la ESO: todo lo que ve el usuario (textos, mensajes, ayuda, commits,
documentación) se escribe en español.

## Control de versiones (obligatorio en cada cambio)

La versión sigue el **versionado semántico** (MAYOR.MENOR.PARCHE), con el criterio explicado al
principio de `CHANGELOG.md`:

- **MENOR** (1.25.0 → 1.26.0): una función nueva, una fase del plan u otra mejora clara.
- **PARCHE** (1.25.0 → 1.25.1): correcciones, retoques visuales, rendimiento, cambios pequeños.
- **MAYOR** (1.x → 2.0.0): solo si algo deja de abrir dibujos, ejercicios u hojas de versiones
  anteriores. Consultarlo antes con el usuario.
- Los cambios que solo tocan documentación (README, PLAN, LEEME, este archivo) no cambian la versión.

En cada commit que cambie la aplicación:

1. Subir `const VERSION = '…'` al principio del `<script>` de `index.html`.
2. Añadir la entrada en `CHANGELOG.md` (arriba, con la fecha, en Añadido / Cambiado / Corregido /
   Mejorado) y quitar de «Sin publicar» lo que se haya hecho.
3. Actualizar la línea «Versión actual» de `README.md`.
4. Poner la versión en el mensaje del commit (por ejemplo «1.25.1: …»).
5. Crear la etiqueta anotada `vX.Y.Z` en ese commit y subirla. Si la sesión no puede subir
   etiquetas, decírselo al usuario con la versión y el commit, para que la cree él.
6. Decirle al usuario la versión nueva al terminar.

Si varios cambios van en el mismo encargo, se agrupan en una sola versión.

## Ramas

Se trabaja en la rama de la sesión y, cuando el usuario lo pide (lo ha pedido siempre), se sube
también a `main`, que publica GitHub Pages en https://skymaker.github.io/DibuTec/.

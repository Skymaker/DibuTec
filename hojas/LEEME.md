# Hojas de práctica

Láminas que diseña el profesor en DibuTec y que el alumno resuelve con los instrumentos y entrega en PDF.

## Cómo se usan

- **Diseñar:** botón «Hojas de práctica» › «Diseñar una hoja nueva». La barra de arriba añade
  rectángulos, líneas, circunferencias, arcos, textos y casillas de datos, y elige el tamaño y la orientación
  de la hoja. El imán pega lo que se mueve a los puntos singulares (bordes y centro de la página, vértices,
  centros, puntos medios, cuadrantes y divisiones) y se ven las distancias a lo que hay alrededor. Con la
  ortogonalidad obligatoria, las líneas y los movimientos van solo en horizontal o en vertical.
  Lo que se dibuja con el portaminas y los instrumentos queda como **referencia** (no se puede
  borrar al resolver y atrae al imán). «Guardar» descarga el archivo `.json` de la hoja.
- **Resolver:** «Abrir una hoja de práctica» (o arrastrar el archivo sobre DibuTec). Las casillas de
  datos se rellenan tocándolas; nombre, curso, clase y colegio se toman de la cartela y se recuerdan.
- **Entregar:** crea un PDF de la hoja (unos 250 ppp) y abre el menú de compartir del dispositivo.
  Si el navegador no puede compartir archivos, el PDF se descarga.
- Se puede abrir una hoja desde la dirección: `index.html?hoja=hojas/paralelas-perpendiculares.json`.

Las hojas de esta carpeta que aparecen en `indice.json` salen en la lista del panel (solo cuando la
aplicación se sirve desde un servidor web, no al abrir `index.html` con doble clic).

## Formato del archivo

```json
{
  "formato": "dibutec-hoja",
  "version": 1,
  "titulo": "Lámina 1 · Paralelas y perpendiculares",
  "hoja": "A4-v",
  "papel": { "papel": "blanco", "hoja": "A4-v", "margen": false },
  "elementos": [ … ],
  "referencias": { "puntos": [ … ], "rectas": [ … ], "arcos": [ … ] }
}
```

Medidas en milímetros, desde la esquina de arriba a la izquierda de la hoja.

| tipo | campos |
|---|---|
| `rect` | `x`, `y`, `w`, `h`, `g` (grosor: 0.25, 0.35, 0.5, 0.7 o 1), `discontinua`, `relleno` (gris), `rot` (giro en grados alrededor del centro, en sentido contrario a las agujas del reloj) |
| `linea` | `x1`, `y1`, `x2`, `y2`, `g`, `discontinua`, `div` (partes iguales: sus divisiones son puntos singulares, no se imprimen) |
| `circulo` | `cx`, `cy`, `r`, `g`, `discontinua`, `relleno`, `div`; con `a0` y `a1` (grados, en sentido contrario a las agujas del reloj desde la derecha) es un arco de `a0` a `a1` |
| `texto` | `x`, `y`, `w`, `h`, `texto` (admite `\n`), `tam` (3, 4, 5.5 u 8 mm), `negrita`, `alinear` (`izquierda`, `centro`, `derecha`) |
| `dato` | `x`, `y`, `w`, `h`, `campo`, `etiqueta` (opcional, cambia el nombre que se ve), `borde` (por defecto `true`) |

Casillas (`campo`): `alumno` (Nombre y apellidos), `nivel` (Curso), `clase`, `colegio`, `fecha`,
`numero` (N.º), `nota` (Calificación: la rellena el profesor), `logo` (el logotipo de la cartela) y
`libre` (otro dato, con la `etiqueta` que se quiera).

`papel` admite las mismas claves que guarda un dibujo: `papel`, `cuadro`, `triangulo`,
`colorLineas`, `colorPapel`, `hoja`, `margen` e `imanCuadricula`.

`referencias` tiene el mismo formato que el dibujo de un archivo de DibuTec (puntos con `etiqueta`,
rectas y arcos con `nombre` opcional, color `c` y grosor `g`).

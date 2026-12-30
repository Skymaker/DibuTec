# Novedades de DibuTec

Todos los cambios de la aplicación, de la versión más reciente a la más antigua.

Se numeran con **versionado semántico** (MAYOR.MENOR.PARCHE):

- **MENOR** sube con cada función nueva (una fase del plan u otra mejora clara).
- **PARCHE** sube con correcciones, retoques visuales y cambios pequeños.
- **MAYOR** solo subiría si un cambio dejara de abrir dibujos, ejercicios u hojas de versiones anteriores.

Las versiones anteriores a la 1.25.0 se han asignado después, revisando la historia del repositorio.
Los cambios que solo tocan el README o el plan no cambian la versión.

## [Sin publicar]

- Pendiente (plan, fase 19): que el alumno pueda guardar en un archivo una hoja de práctica a medias.

## [1.28.0] – 2026-12-30

### Añadido
- Hojas de práctica: **notación de dibujo técnico en los textos**. Botones «Segmento» (barra encima de las
  letras elegidas: A̅B̅), «Ángulo» (símbolo sobre la letra del vértice: Â) y «°». Se guardan con marcas de
  Unicode, que se ven igual al escribir, y DibuTec traza la barra y el símbolo en la hoja y en el PDF.

### Cambiado
- Las herramientas para diseñar hojas de práctica están en una **paleta azul al lado de la barra de
  herramientas** (abajo, encima de la barra, en vertical); la ventana de arriba queda más pequeña.

### Corregido
- Al salir del diseño de una hoja de práctica (o de probarla) ya no se queda en la hoja normal lo del
  diseño: vuelve el dibujo que había antes, con su deshacer.

## [1.27.0] – 2026-12-30

### Añadido
- Hojas de práctica, diseño:
  - **Circunferencias y arcos**: la circunferencia se arrastra del centro al radio; el arco, del centro al
    principio y después alrededor hasta el final (en un sentido u otro). Asas para el radio y los extremos,
    y campos de radio, principio y fin.
  - **Giro de los rectángulos** con un asa redonda (se pega cada 15°) o con el campo «Giro»; se estiran
    girados y se pueden elegir por cualquier parte.
  - **Dividir en partes iguales** las líneas y los círculos (2 a 12): las divisiones son puntos singulares
    que atraen, con una marquita al diseñar, y no se imprimen.
  - **Ortogonalidad obligatoria**: líneas y movimientos solo en horizontal o en vertical, y giros y arcos de
    15 en 15°.
  - **Distancias a los elementos de alrededor** al mover, estirar o crear (y a los bordes de la hoja si no
    hay nada en medio).
- Los cuadrantes, extremos, puntos medios y divisiones de los círculos también son puntos singulares, al
  diseñar y al resolver.

## [1.26.0] – 2026-12-30

### Añadido
- Hojas de práctica, diseño: **imán a los puntos singulares** (bordes, esquinas y centro de la página;
  vértices, puntos medios y centros de rectángulos, textos y casillas; extremos y puntos medios de las
  líneas; referencias), con guías y la distancia en milímetros, y las distancias a los bordes de la hoja
  al mover, estirar o crear un elemento. Botón para activarlo o desactivarlo.
- Al dibujar con el portaminas y los instrumentos sobre una hoja de práctica, esos puntos también atraen.

### Corregido
- Diseño en tableta: ya no sale la lupa al arrastrar (parecía un zoom); arrastrar en un sitio vacío
  mueve la hoja, que puede quedar por debajo de la ventana de opciones.
- Se pueden elegir, mover y borrar las referencias, y lo que queda dentro de otra caja.

### Cambiado
- Con dos dedos, el zoom solo empieza al abrir o cerrar los dedos; mientras tanto solo se mueve la hoja.

## [1.25.0] – 2026-12-30

### Añadido
- **Hojas de práctica** (fase 18): botón y panel con los apartados Diseñar y Resolver.
  - Diseño: rectángulos, líneas, textos y casillas de datos (nombre, curso, clase, colegio, fecha,
    n.º, calificación, logotipo y otro dato); tamaño y orientación de la hoja; mover, asas, duplicar,
    borrar y deshacer. Lo dibujado con los instrumentos queda como referencia.
  - Guardar la hoja en un archivo `.json`, probarla y volver al diseño.
  - Resolver: referencias protegidas y casillas que se rellenan tocándolas (fecha con calendario).
  - Entregar: PDF de la hoja y menú de compartir del dispositivo (o descarga).
  - Hoja de ejemplo en `hojas/` y formato en `hojas/LEEME.md`.
- Número de versión al pie de la configuración y de la ayuda, y este archivo de novedades.

### Cambiado
- La barra lateral se aprieta en pantallas apaisadas poco altas para que quepan todos los botones.
- Lo pendiente de guardar se guarda al cerrar o esconder la página.

## [1.24.2] – 2026-12-30

### Mejorado
- Rendimiento: los nombres de puntos y líneas se colocan con una rejilla (unas 25 veces más rápido en
  dibujos grandes); la sombra del compás 2D y el compás 3D solo se pintan en su rectángulo.

## [1.24.1] – 2026-11-22

### Cambiado
- Calendario propio de la cartela, que se abre encima de la casilla de la fecha.

## [1.24.0] – 2026-11-22

### Añadido
- Cartela con Nivel, Clase y Fecha por separado; la fecha se pone sola al empezar una hoja nueva.

## [1.23.1] – 2026-11-22

### Cambiado
- Ayuda: apartados y teclas en el mismo orden que los iconos de la barra.

## [1.23.0] – 2026-11-22

### Añadido
- Compás: las partes negras de las patas giran en su tornillo para radios de 5 a 12 mm (2D y 3D).

## [1.22.0] – 2026-11-22

### Añadido
- Hoja nueva: guarda los instrumentos, los devuelve a un sitio ordenado y pone el portaminas con el
  primer color y grosor.

## [1.21.0] – 2026-11-22

### Añadido
- Tornillo de ajuste del compás 2D con las medidas del 3D; la rueda gira y ajusta la abertura
  (arrastrándola o con la rueda del ratón).
- Cursores propios en SVG.

## [1.20.0] – 2026-11-22

### Cambiado
- Compás 2D como el 3D: topes de 12 a 105,8 mm, giro sobre las puntas, sombra proyectada y aguja azul.

## [1.19.0] – 2026-11-22

### Añadido
- Opción «Compás en 3D» en la configuración (fase 17).

## [1.18.5] – 2026-11-22

### Corregido
- Compás 3D: ruedecitas cilíndricas con su tornillo en el eje.

## [1.18.4] – 2026-11-22

### Corregido
- Compás 3D: el modelo se lee sin caché antigua y la ayuda no tapa la barra.

## [1.18.3] – 2026-11-22

### Cambiado
- Compás 3D: aguja de la punta seca metálica y azul oscuro.

## [1.18.2] – 2026-11-22

### Cambiado
- Compás 3D: materiales iguales unificados.

## [1.18.1] – 2026-11-22

### Cambiado
- Compás 3D: modelo retocado en Blender.

## [1.18.0] – 2026-11-22

### Añadido
- Prueba de compás 3D con funcionamiento mecánico (`compas3d.html`, fase 16).

## [1.17.3] – 2026-11-21

### Corregido
- Compás: cada pata gira en su tornillo; abertura limitada de 12 a 110 mm.

## [1.17.2] – 2026-11-21

### Cambiado
- Compás con el alzado y la planta del dibujo de referencia.

## [1.17.1] – 2026-11-21

### Cambiado
- Piezas del compás ordenadas en `tumbado/` y `de-pie/`, con la vista completa tumbada.

## [1.17.0] – 2026-11-21

### Añadido
- Compás dibujado con piezas SVG retocables (fase 15).

## [1.16.1] – 2026-11-21

### Corregido
- Compás: sin marca y con la cabeza en proporción.

## [1.16.0] – 2026-11-21

### Cambiado
- Compás con el diseño de un compás de bigotera escolar.

## [1.15.3] – 2026-11-21

### Corregido
- Compás: la mina no se apoya sola al volver a girar.

## [1.15.2] – 2026-11-21

### Cambiado
- Color Grafito de fábrica: #757575.

## [1.15.1] – 2026-11-21

### Corregido
- Ejercicios de 1.º ESO fuera de la cartela.

## [1.15.0] – 2026-11-21

### Añadido
- Tema «Currículum 1.º ESO» con los ejercicios de la guía de dibujo técnico (fase 14).

## [1.14.1] – 2026-11-20

### Cambiado
- Compás sin cabeceo y con movimiento suave.

## [1.14.0] – 2026-11-20

### Añadido
- Dibujar solo dentro de la hoja o del marco, y cartela opcional.

## [1.13.0] – 2026-11-20

### Añadido
- Paleta del portaminas personalizable y compás que se pone de pie al trazar.

## [1.12.0] – 2026-11-20

### Añadido
- Pasos y condiciones optativos en los ejercicios.

## [1.11.5] – 2026-11-20

### Cambiado
- Nombres al completar cada paso de un ejercicio, sin superponerse.

## [1.11.4] – 2026-11-20

### Corregido
- Arcos con corte elegido más robustos; nombres del ejercicio en el dibujo; movimiento libre.

## [1.11.3] – 2026-11-20

### Añadido
- Editor: botón «Comprobar» (F7) para forzar la revisión.

## [1.11.2] – 2026-11-20

### Corregido
- Editor: la revisión se pone al día en todo el panel tras cada cambio.

## [1.11.1] – 2026-11-20

### Añadido
- Elegir en qué corte va el arco cuando puede cortar dos veces a una línea.

## [1.11.0] – 2026-11-20

### Añadido
- Herramienta Nombrar, nombres en cascada y elegir el corte bueno; centrar la solución.

## [1.10.2] – 2026-11-20

### Añadido
- Ejercicio guiado: dividir un segmento en 5 partes con Thales.

## [1.10.1] – 2026-11-20

### Cambiado
- Editor: vista previa más fiel, aviso de puntos ambiguos y series de pasos.

## [1.10.0] – 2026-11-19

### Añadido
- Editor gráfico de ejercicios guiados (`editor.html`, fase 13).

## [1.9.0] – 2026-11-19

### Añadido
- Ejercicios guiados agrupados por temas, desplegables y ordenables (fase 12).

## [1.8.1] – 2026-11-19

### Corregido
- Instrumentos volteados: asas, candado y botón de voltear sin reflejar.

## [1.8.0] – 2026-11-19

### Añadido
- Botón para dar la vuelta a la escuadra y el cartabón (fase 11).

## [1.7.2] – 2026-11-18

### Cambiado
- Transportador sin la franja de regla: el canto recto vuelve a ser la línea de 0°-180°.

## [1.7.1] – 2026-11-18

### Cambiado
- Transportador como uno escolar: base con regla, línea de 0°-180° impresa y hueco en D.

## [1.7.0] – 2026-11-18

### Añadido
- Barrita del portaminas con color y grosor, y opciones del imán en la configuración (fase 10).

## [1.6.0] – 2026-11-18

### Añadido
- Instrumentos configurables en color y tamaño, verdes por defecto y con el nombre de DibuTec (fase 9).

## [1.5.1] – [1.5.4] – 2026-11-18

### Cambiado
- Icono: escuadra y cartabón (cuatro retoques hasta dejarlos unidos por la hipotenusa y centrados).

## [1.5.0] – 2026-11-18

### Añadido
- Icono de la aplicación y manifiesto para instalarla.

## [1.4.1] – 2026-11-18

### Corregido
- La barra de la goma se oculta al cambiar de herramienta.

## [1.4.0] – 2026-11-18

### Añadido
- Goma: cambio rápido de modo y tamaño configurable.

## [1.3.0] – 2026-11-18

### Añadido
- Compás: apoyar o levantar la mina y decidir cuándo pinta.

## [1.2.0] – 2026-11-18

### Añadido
- Goma que borra a trozos.

## [1.1.0] – 2026-11-18

### Añadido
- Ejercicios guiados en archivos JSON independientes (fase 8).

## [1.0.0] – 2026-11-18

Primera versión completa.

### Añadido
- Guardado automático, guardar y abrir archivos, exportar imagen PNG, lupa de precisión y ayuda (fase 7).

## [0.7.2] – 2026-11-18

### Corregido
- Compás: las marcas de los instrumentos tienen prioridad sobre el trazo de las líneas.

## [0.7.1] – 2026-11-18

### Añadido
- Girar desde un punto marcado e imán sobre las líneas.

## [0.7.0] – 2026-11-18

### Añadido
- Transportador (fase 6).

## [0.6.0] – 2026-11-18

### Añadido
- Compás (fase 5).

## [0.5.0] – 2026-11-18

### Añadido
- Escuadra, cartabón, deslizamiento entre instrumentos y candado (fase 4).

## [0.4.0] – 2026-11-18

### Añadido
- Regla (fase 3).

## [0.3.0] – 2026-11-18

### Añadido
- Portaminas, puntos magnéticos, goma y deshacer/rehacer (fase 2).

## [0.2.0] – 2026-11-18

### Añadido
- Papel configurable y panel de configuración (fase 1b).

## [0.1.0] – 2026-11-18

### Añadido
- Base de la aplicación: estructura, iconos, lienzo en capas, milímetros reales, zoom y desplazamiento (fase 1).

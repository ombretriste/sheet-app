# SheetCTRL

Versión 0.5.0 · by OmT Finance

App web (PWA) de hojas de cálculo sencillas, compatible con archivos `.xlsx` de Excel. Mismo estilo que
las demás apps de OmT Finance, en verde hoja. Los libros se guardan en el dispositivo y, con una cuenta de CloudCTRL (⋯ → Ajustes → Nube), también en la nube, cifrados. `cloud.js` es una copia del de cloudctrl.

## Estilo (desde la 0.3.0, como UnderCTRL 2.0, PayCTRL 2.0 y las demás)

- **Estilo Apple por defecto**: fondo liso negro o gris claro, libros en una lista agrupada con separadores, botones y controles de iOS, barras de material translúcido y colores del sistema; la rejilla usa los mismos colores (`--cell`, `--grid`, `--head`, `--head-on`, `--sel`). Va en `html[data-ui="apple"]`, bloque al final de `styles.css`. El **estilo OmT** de siempre (fondos de color) queda como opción en ⋯ → Opciones de visualización (`display.ui`, también en `boot.js` antes de pintar).
- **Icono nuevo**: una tabla blanca con una casilla marcada sobre un cuadrado con degradado verde (`logoSVG`, `icons/icon.svg`; PNG con `qlmanage -t -s 512` + `sips`, el maskable con el dibujo al 80 %).
- **Entrada el doble de rápida**: el icono aparece, la tabla se dibuja, se marca la casilla y lo recorre un brillo (`.lg-*` en `.splash`); el cristal dura 0,7 s. `SHINE_DELAY_MS`/`SHINE_CYCLE_MS` en `app.js` deben coincidir con `.lg-shine`.
- Fondos OmT con colores más vivos y distintos entre sí.
- **Menú ⋯ por bloques** desplegables, uno abierto a la vez (0.5.0): en la lista, Nuevo libro y Abrir archivo sueltos, Ajustes y Ayuda; en un libro, Guardar como y visualización sueltos, Herramientas y Ayuda.
- **Instrucciones de uso** en ⋯ → Ayuda (5 apartados plegables, `HELP` en `app.js`).

## Qué hace

- **Libros y hojas:** varios libros con varias hojas; se guardan solos en IndexedDB.
- **Fórmulas:** más de 100 funciones en español (`=SUMA(A1:A3;1,5)`), con autocompletado y ayuda de argumentos:
  matemáticas, estadística, condicionales, lógica, texto, fechas, búsqueda y finanzas. También admite los
  nombres en inglés. Las referencias se pueden señalar con el ratón o el dedo.
- **Formato:** negrita, cursiva, colores, bordes, alineación, ajuste de texto, combinar casillas y formatos
  de número, moneda, porcentaje y fecha.
- **Edición:** deshacer, copiar y pegar (también con Excel), rellenar series, ordenar, buscar y reemplazar,
  insertar y eliminar filas y columnas, ocultarlas, fijar paneles y zoom.
- **Archivos:** abre `.xlsx` y `.csv` (también arrastrándolos a la ventana). **Guardar como** (botón Guardar, ⋯ o ⌘S, desde la 0.4.0) tiene las dos opciones a la vista, **Este dispositivo** o **CloudCTRL** (como archivo, cifrado; guardar otra vez lo actualiza), y el formato: `.xlsx` (el libro) o `.csv` (la hoja activa).

## Cómo está hecho

- `engine.js`: direcciones, tokens, fórmulas, funciones y formatos de número, sin DOM. Las fórmulas se
  guardan como en el `.xlsx` (inglés, coma entre argumentos) y se traducen al mostrarlas (`toLocal`,
  `fromLocal`). El cálculo es perezoso: cada cambio sube una generación y solo se recalcula lo que se pide.
- `xlsx.js`: lector y escritor propios, sin librerías (ZIP con `DecompressionStream` y `CompressionStream`,
  XML con `DOMParser`). También el CSV.
- `app.js`: la rejilla se pinta en un `canvas` bajo un contenedor con desplazamiento nativo.

## Límites conocidos

- No se conservan gráficos, imágenes, tablas dinámicas, comentarios, formato condicional, validación de
  datos ni macros: al abrir un archivo con alguna de esas partes se avisa, y el original no cambia.
- Una función que SheetCTRL no conoce conserva su fórmula y su último resultado guardado, sin recalcular.
- Sin filtros automáticos ni gráficos.
- El `.xls` antiguo no se puede abrir.

## Seguridad

- **En el dispositivo**: los libros están en IndexedDB del navegador, aislados de otras webs y apps y protegidos por el bloqueo del móvil.
- **En la nube** (opcional, CloudCTRL): contenido y nombres se cifran en el dispositivo antes de subir; el servidor solo ve bloques ilegibles.
- **Política de seguridad (CSP) y cabeceras** en `vercel.json`, como en las demás apps: solo se ejecuta código de la propia app (nada en línea: lo que iba en `index.html` está en `boot.js`), solo se conecta a su servidor y a CloudCTRL, no se puede incrustar en otra web (`frame-ancestors 'none'`), `nosniff`, `no-referrer` y `Permissions-Policy` (sin cámara, micrófono ni ubicación).
- **Datos validados al cargar**: los libros que llegan de la nube o de otro dispositivo solo admiten tipos, números y colores esperados; los colores de un `.xlsx` solo se aceptan en hexadecimal, y todo texto se escapa al mostrarse.

## Puesta en marcha (Vercel)

Proyecto estático sin variables. Activar Web Analytics.

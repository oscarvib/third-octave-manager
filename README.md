# Third-Octave Manager

Herramienta en un único archivo HTML para gestionar y visualizar medidas de ruido y vibraciones en bandas de tercio y de octava. Funciona sin instalación: basta con abrir `third-octave-manager.html` en Chrome o Edge.

## Qué hace

- **Árbol de medidas editable**: carpetas y subcarpetas con clic derecho, renombrar, mover, arrastrar y soltar, deshacer.
- **Importación**
  - Excel del sonómetro Brüel & Kjær 2250 (tercios, LAeq/LCeq/LZeq, ponderación A/C/Z).
  - Señales temporales UNV (dataset 58/58b): PSD de Welch (Hann, 50 %, Δf 1 Hz) integrada por banda; nombre de canal leído del registro 9.
  - Tiempo de reverberación desde señales UNV (ISO 3382-2): respuesta impulsiva o caída de ruido interrumpido, filtros de banda de fase cero, T20/T30/EDT por banda con indicadores de calidad y media de posiciones.
  - Espectros UNV (dataset 58 con abscisa en frecuencia: espectro, autoespectro, PSD; los complejos se toman en módulo): se guardan como banda estrecha y se calculan los tercios u octavas. Referencia 20 µPa (aire) o 1 µPa (agua, detectado en los hidrófonos).
  - Ensayos de impacto UNV (FRF, coherencia, PSD, 1/3 octava y señales temporales): carpeta propia con subcarpetas; las FRF y coherencias no se mezclan con los espectros de nivel; en el driving point se calculan las líneas de rigidez y masa.
  - Excel de espectros FFT de vibraciones (se descartan las líneas por debajo de 1 Hz).
  - Excel de aislamiento a ruido aéreo: R', R'w (C; Ctr) según ISO 717-1, DnT,w, corrección por ruido de fondo (ISO 16283-1) y curvas de decaimiento con T20/T30, recta de regresión e indicadores ξ y C.
- **Visualización**
  - Bandas, banda estrecha o ambas; escala Y en dB o lineal (RMS); zoom en X con autoescalado de Y.
  - Cursor sobre bandas o sobre banda estrecha, con lectura de valores.
  - Vibración como velocidad o aceleración (solo visualización).
  - Ponderación de respuesta humana **Wm** (ISO 2631-2 / ISO 20283-5), aplicada a bandas, banda estrecha y totales.
  - Media energética de la carpeta: añadida a las curvas o «solo la media».
  - Comparación de medias energéticas de varias carpetas (o de las subcarpetas de una carpeta); cualquiera puede marcarse como ruido de fondo (área sombreada y diferencia al fondo en el cursor).
  - Los ajustes de visualización se guardan por carpeta y se aplican a todos sus espectros.
- **Curvas límite**: clic derecho en una carpeta → *New limit curve…*; se pegan los valores desde Excel indicando el tipo de espectro (1/3, 1/1 o banda estrecha), el rango de frecuencias y las unidades. En cualquier vista, el menú *Limits* las dibuja sobre los espectros.
- **Curvas de ponderación**: clic derecho en una carpeta → *New weighting curve…*, pegando ganancias en dB o factores lineales. En una carpeta o medida, *Weighting curve* la aplica a todos sus espectros (interpolada en frecuencia logarítmica para la banda estrecha).
- **Imágenes de informe** (PNG para Word): título, resultado, leyenda con valores del cursor y pie; opción de guardar en un paso las imágenes de todas las medidas de una carpeta con la misma apariencia y el mismo eje Y.
- **Proyectos**: guardar, guardar como y abrir (`.json`), exportar a Excel; recuperación de la última sesión.

## Uso

**En línea:** https://oscarvib.github.io/third-octave-manager/ (siempre la última versión). En Chrome o Edge se puede instalar como aplicación con su propio icono: botón de instalar en la barra de direcciones, o menú ⋮ → *Enviar, guardar y compartir* → *Instalar página como aplicación*. Una vez instalada, también abre sin conexión.

**Archivo local:**

1. Abre `third-octave-manager.html` en el navegador.
2. Importa los archivos con **Import Excel / UNV** o arrastrándolos sobre una carpeta del árbol.
3. Guarda el proyecto con **Save** para conservar el árbol y los espectros. Las señales temporales UNV no se guardan en el proyecto, solo sus espectros.

El archivo suelto necesita internet para cargar la librería de lectura de Excel (SheetJS) y las fuentes. La versión en línea / instalada las lleva incluidas (`lib/`, `fonts/`) y funciona sin conexión.

## Licencias de terceros

- SheetJS Community Edition 0.18.5 — Apache 2.0 (`lib/SheetJS-LICENSE.txt`).
- IBM Plex — SIL Open Font License 1.1 (`fonts/OFL.txt`).

## Versiones

La versión aparece junto al título de la aplicación (por ejemplo `v1.0`) y se guarda también dentro de cada proyecto `.json`.

| Versión | Fecha | Cambios |
|---|---|---|
| 2.19 | 30/11/2026 | Rango de frecuencias (Bands desde–hasta y zoom) por espectro: cambiado en una medida solo afecta a ella («own range», también en las vistas de carpeta); cambiado en una carpeta se aplica a todas sus medidas y subcarpetas. «use the folder's» vuelve al rango de la carpeta. |
| 2.18 | 30/11/2026 | El zoom de frecuencia (rueda, botones +/−, arrastre) también acota los valores globales: cuentan solo los tercios con su centro dentro del zoom y la banda estrecha que les corresponde; doble clic vuelve al total completo. |
| 2.17 | 30/11/2026 | Al acotar el rango de bandas (Bands desde–hasta), los tercios y la banda estrecha de fuera cuentan como cero: desaparecen de la gráfica, de la tabla, de las medias y de los valores globales (también con la conversión a velocidad). El total indica el rango usado. |
| 2.16 | 29/11/2026 | Señales temporales UNV: rango de tercios automático por defecto, desde la primera banda que resuelve el espectro (borde inferior y ancho ≥ Δf) hasta el ancho de banda de análisis fs/2.56. Se puede seguir fijando a mano (desde 1 Hz). |
| 2.15 | 29/11/2026 | Señales temporales: filtro paso alto (High-pass [Hz]) en el procesado; las líneas por debajo se quitan de las bandas, de la banda estrecha y del valor global. |
| 2.14 | 29/11/2026 | Banda estrecha completa: se dibuja desde su primera línea hasta la última aunque quede fuera de los tercios elegidos, y en las señales temporales UNV se calcula hasta fs/2.56 (ancho de banda del analizador). |
| 2.13 | 21/11/2026 | Imágenes de informe de FRF y coherencia con las mismas opciones que los espectros (formato, cabecera, leyenda, tamaños de letra, rango de frecuencias, grosor de curva, guardado por carpeta, «Same as folder» y guardar todas las de la carpeta). Carpeta de coherencia rediseñada: mediana por tercio de octava, umbral γ², vista superpuesta o un panel por canal, calidad por canal (rango válido, media, caídas) y tabla de tercios coloreada. |
| 2.12 | 21/11/2026 | Importación de ensayos de impacto UNV (FRF, coherencia, PSD, 1/3 octava, temporales) en subcarpetas propias; vista FRF (acelerancia, movilidad, receptancia, rigidez dinámica, masa aparente, impedancia) con fase y coherencia; líneas de masa y rigidez del driving point. |
| 2.11 | 19/11/2026 | Fondo en gris claro (discontinuo y con área sombreada) para no confundirlo con la media negra; con «solo la media» y fondo, la media pasa a azul intenso. |
| 2.10 | 18/11/2026 | Corregido: al guardar las imágenes de toda una carpeta no salían las curvas límite. |
| 2.9 | 18/11/2026 | Leyenda del informe: valores en el cursor o valor global (suma energética), independiente de dibujar la línea del cursor; con una sola medida salen la medida, el fondo y los límites (estos sin valor total). |
| 2.8 | 18/11/2026 | Informe de una medida: su fila y su valor global siempre en la leyenda (también con fondo y límites). Barras en azul claro y banda estrecha en azul intenso para distinguirlas del fondo gris. Límites de bandas dados solo en algunos puntos: se completan las bandas intermedias. |
| 2.7 | 18/11/2026 | Imágenes de informe: tamaño de letra de la cabecera ajustable; leyenda debajo de la gráfica en una sola columna; opción para quitar o poner la etiqueta de ponderación (p. ej. Lv(Wd) / Lv) en los textos. |
| 2.6 | 18/11/2026 | Las barras del espectro de una medida se dibujan blancas con contorno azul (también la columna del total). |
| 2.5 | 17/11/2026 | Copiar los parámetros de impresión de una carpeta a otras: «Same as folder» en la ventana de imagen, o clic derecho → Copy / Paste print settings (también a subcarpetas o a varias carpetas seleccionadas). La línea de detalle de cada carpeta se conserva. |
| 2.4 | 17/11/2026 | El fondo se rotula solo «BACKGROUND», también con curva de ponderación. |
| 2.3 | 17/11/2026 | La curva de ruido de fondo se rotula «BACKGROUND» en gráficas, tablas, cursor e informes (su origen queda en la tabla y en el texto emergente). |
| 2.2 | 17/11/2026 | Tamaño ajustable de los números y de los títulos de los ejes en las imágenes de informe (80–200 %), guardado por carpeta. |
| 2.1 | 17/11/2026 | Los parámetros de impresión (tamaño, cabecera, línea de detalle, leyenda) se guardan por carpeta, dentro del proyecto. |
| 2.0 | 17/11/2026 | Imágenes de informe: formatos 16:9, 3:2, 4:3, cuadrado, vertical o a medida, de 1200 a 3000 px (con tamaño a 300 dpi); cabecera con partes activables y título y línea de detalle editables; leyenda a la derecha, debajo o sin ella, con elementos activables. Formatos cuadrados también en reverberación y aislamiento. |
| 1.9 | 17/11/2026 | La curva de ponderación de usuario no se aplica al ruido de fondo (se muestra «unweighted»). |
| 1.8 | 17/11/2026 | Al editar curvas límite o de ponderación, los valores aparecen en dos columnas (frecuencia, valor) y la vista previa muestra la frecuencia de cada punto. |
| 1.7 | 17/11/2026 | Curvas de ponderación de usuario (tercios, octavas o puntos) como elementos editables del árbol; se aplican a todas las medidas de una carpeta (bandas, banda estrecha y totales). |
| 1.6 | 17/11/2026 | Curvas límite de cliente (tercios, octavas o banda estrecha) guardadas en carpetas: se pegan desde Excel (columna, fila o pares frecuencia-valor) en dB o en unidades lineales; se dibujan sobre los espectros, con margen en el cursor y bandas que superan el límite en rojo. |
| 1.5 | 17/11/2026 | Ruido de fondo = media energética de cualquier otra carpeta, también sobre una medida individual (línea discontinua gris y diferencia al fondo). |
| 1.4 | 17/11/2026 | Comparación por medias energéticas de carpetas (selección de varias carpetas o subcarpetas de una carpeta); opción «solo la media»; curva de ruido de fondo sombreada con diferencia al fondo en el cursor. |
| 1.3 | 17/11/2026 | Tiempo de reverberación (ISO 3382-2) desde señales UNV: respuesta impulsiva (integración inversa de Schroeder, truncado de Lundeby) o ruido interrumpido; T20, T30, EDT, ξ, C, INR; media de posiciones e imagen de informe. |
| 1.2 | 15/11/2026 | La versión instalada funciona totalmente sin internet: la librería de Excel (SheetJS) y las fuentes van incluidas en el repositorio y se guardan al instalar. |
| 1.1 | 12/11/2026 | Importación de espectros UNV (sonómetro, hidrófono, acelerómetros) con cálculo de bandas; referencia 1 µPa para hidrófonos. |
| 1.0 | 12/11/2026 | Primera versión publicada en GitHub: importación 2250, UNV, FFT y aislamiento; ponderación Wm; imágenes de informe por carpeta; icono e instalación como aplicación. |

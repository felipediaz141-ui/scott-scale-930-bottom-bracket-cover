# Tapa de acceso al pedalier para Scott Scale 930 (2023)

**Español** · [English — Bottom bracket access cover](README.en.md)

Tapa de repuesto imprimible en 3D para la abertura de acceso al cableado bajo el pedalier. La V3 se imprime en **una sola pieza**. La cara lisa queda hacia fuera y la pestaña redondeada recorre todo el perímetro interior.

> **Kit original SCOTT 297133** · [EAN 7615523830282](https://r2-bike.com/SCOTT-Cable-Guide-Kit-Downtube-Cover-Scale-Carbon-2023)
>
> El [manual de la Scale 2023, pág. 9](https://asset-misc.scott-sports.com/Sca/Scale_Manual_A4_2023_BIKE_SCOTT-Sports_ES_2029976_2.pdf#page=9) identifica el kit de guías de cable y tapa del tubo diagonal para cuadros de carbono como `SCO CABLE GUIDE KIT DT COV.SCALE CB 23`. El STL reproduce únicamente la tapa inferior del pedalier.

**[Descargar el STL para imprimir](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/download/v3.0.0/scott-scale-930-cover-v3-49x39.stl)** · [Modelo editable en Blender](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/download/v3.0.0/scott-scale-930-cover-v3.blend) · [Descargar el proyecto completo](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/archive/refs/tags/v3.0.0.zip)

![Vista interior de la tapa V3 en su orientación de impresión, con la pestaña continua hacia arriba](images/cover.png)

## Compatibilidad

El autor imprimió la V3 y comprobó que encajó correctamente en su **Scott Scale 930 de carbono, modelo 2023, talla M**. Es una prueba en un solo cuadro. No se ha comprobado el ajuste en otras tallas, años o modelos, ni la duración a largo plazo.

Mide el hueco y su rebaje antes de imprimir. Los **49 × 39 mm corresponden al exterior** de la tapa. El hueco que recibe la pestaña es más pequeño.

| Referencia | Medida |
| --- | ---: |
| Exterior del STL, largo × ancho × alto | 49 × 39 × 7 mm |
| Hueco de referencia en el cuadro, aproximado | 40 × 30 mm |
| Cuello de encaje | 39,6 × 29,6 mm |
| Labio de retención en su punto más ancho | 41,3 × 31,3 mm |
| Espesor de la base | 1,6 mm |
| Entrada al cuadro desde la cara de apoyo | 5,4 mm |

![Perfil lateral de la tapa, con la base plana abajo, el cuello y el labio de retención redondeado arriba](images/side-profile.png)

## Cómo imprimirla

1. Abre [el único STL del proyecto](print/scott-scale-930-cover-v3-49x39.stl) en tu laminador. Si descargaste el ZIP, extrae su contenido y busca la carpeta `print/`.
2. Selecciona **milímetros y escala del 100 %**. Comprueba que la pieza mide 49 × 39 × 7 mm. Si el tamaño no coincide, revisa las unidades antes de laminar.
3. Apoya la **cara exterior lisa sobre la cama** y deja la pestaña hacia arriba, como en el primer render.
4. Como punto de partida para impresión FDM, usa **TPU flexible 95A**, boquilla de 0,4 mm, capas de 0,20 mm y tres paredes. Ajusta la temperatura y la velocidad al filamento y a tu impresora. Revisa en la vista por capas que el labio salga completo.

Estos parámetros son sugerencias. El labio necesita flexionar al introducirse. Un material rígido puede dificultar el encaje.

## Antes de usar la bicicleta

- Retira los hilos de impresión y comprueba que el borde quede liso.
- Localiza la funda que cruza el hueco en diagonal. La prueba de encaje no determina la holgura interna. Comprueba que la pestaña no pellizque ni desplace la funda y que el cable pueda funcionar con normalidad.
- Alinea la tapa con el rebaje y presiónala suavemente con los dedos, sin herramientas. Si ofrece demasiada resistencia, retírala y revisa las medidas.
- Comprueba que el borde asiente en todo el perímetro, que la tapa quede sujeta y que las bielas giren libremente. Si se mueve, roza o presiona el cableado, retírala antes de rodar.

## Cómo modificar el diseño

Abre [el archivo de Blender](source/scott-scale-930-cover-v3.blend) en **Blender 5.3**, versión usada para comprobarlo. El archivo contiene un único objeto con el modificador de nodos de geometría **Cotas (mm)**.

- Para adaptar la base, cambia **Largo exterior** y **Ancho exterior**.
- Para adaptar el encaje, ajusta **Hueco largo**, **Hueco ancho** y **Radio hueco**. El valor **Holgura** se aplica por lado. Con 0,20 mm, un hueco de 40 mm da un cuello de 39,6 mm.
- **Altura cuello** ajusta la ranura y **Vuelo labio** cambia cuánto sobresale el labio por cada lado. Modifica una cota cada vez y prueba el resultado.

Guarda una copia. Exporta el objeto seleccionado como STL con los modificadores aplicados, escala 1,0 y la conversión de unidades de escena desactivada. Este archivo ya usa una unidad de geometría por milímetro. Verifica el tamaño de nuevo en el laminador.

[Medidas y archivos en JSON](model.json) · [Versión V3 y sumas SHA-256](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/releases/tag/v3.0.0)

## Comparte tu experiencia

Si has probado otra talla, [abre una incidencia](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover/issues/new) e indica el año, la talla, las medidas del hueco, el material y cómo quedó el ajuste. Si adjuntas fotos, evita incluir números de serie o datos personales.

## Licencia y atribución

Diseño independiente de la comunidad. Scott y Scale se mencionan para identificar la compatibilidad. Este proyecto no está afiliado a la marca ni cuenta con su certificación.

El modelo, el STL, los renders y la documentación se comparten bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es) · [Texto de la licencia](LICENSE). Puedes utilizarlos, modificarlos y compartirlos, incluso comercialmente. Al redistribuir el material, da crédito, conserva el enlace a la licencia e indica los cambios. Se ofrece sin garantía.

Ejemplo de atribución para la versión original

> [Tapa de acceso al pedalier para Scott Scale 930, V3](https://github.com/felipediaz141-ui/scott-scale-930-bottom-bracket-cover) por [@felipediaz141-ui](https://github.com/felipediaz141-ui), bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

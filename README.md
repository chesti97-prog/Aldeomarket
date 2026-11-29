# AldeoMarket 7.0 · SmartCart

Actualización sobre 6.8 corregida. La clave de datos sigue siendo `aldeomarket-v1`; no borres el almacenamiento. Haz una copia de seguridad antes de actualizar y conserva la misma URL.

## Compra
- **Preparar:** catálogo base de 180 referencias en 11 grupos. Abre una categoría o busca por nombre; marca lo que necesitas. Los productos no elegidos no forman parte del carrito, no se contabilizan y no se ofrecen automáticamente como coincidencias de una compra activa. Los productos propios, conocidos y favoritos se incorporan a la vista del catálogo sin duplicar la identidad por nombre normalizado. Los favoritos existentes aportan sus cantidades y formatos.
- **En tienda:** muestra solo tu lista activa. Desmarca lo que metes en el carro; pasa a la sección de recogidos. Puedes devolverlo a pendientes. Nada se gasta hasta confirmar una compra. Se mantiene la selección al cerrar y abrir la aplicación; el modo de pantalla se reinicia a Preparar al recargar.
- Edita cantidades y formatos con el lápiz. Los formatos especiales de packs se mantienen exclusivamente para leche, agua y yogures. Las unidades normales representan la cantidad real; puedes ajustar peso, volumen o unidades antes de escanear.
- La previsión suma precios anotados o estimados a partir de tickets comparables; indica los artículos sin precio. No es el gasto efectivo. Si no hay precio comparable no se inventa uno.
- **Escanear ticket** utiliza el motor AldeoVision de 6.8 corregida y la misma lista activa, incluidos los artículos ya recogidos. Revisa cantidades, coincidencias y posibles packs como siempre. **Cerrar registrados** retira únicamente las filas vinculadas a tickets ya guardados, sin borrar tickets, gastos ni existencias.
- **Registrar sin ticket** es una alternativa, no un paso previo a escanear el mismo ticket. Confirma importes reales y si deseas registrar gastos/despensa. Si registras manualmente, no importes la misma compra después. Higiene y hogar no se añaden a la despensa alimentaria por esta vía.
- Los productos no seleccionados siguen disponibles para la próxima compra. No se añade un catálogo ficticio al historial de compras ni se modifica el presupuesto mensual al marcar/desmarcar.

## Actualización
Sube los 21 archivos del ZIP (incluido el nuevo `shop70.js` y `sw.js` actualizado) al mismo repositorio de GitHub Pages. Vuelve a abrir la app; si ves la versión anterior, ciérrala y vuelve a abrirla tras la publicación. No elimines la app ni su almacenamiento sin exportar primero tus datos.

## Verificación
Pruebas de interfaz en Chromium móvil simulado con HTML y scripts reales, y almacenamiento simulado: selección/desselección, recuperación de la selección guardada, marcado en tienda, packs de leche (2 × 6 L), registro manual de leche y detergente sin incorporar el detergente a la despensa, conciliación de ocho artículos del ticket de Lidl (25,26 €, descuento de 1,02 €), vinculación y cierre de una fila registrada sin modificar el gasto. No se ha probado el OCR de fotografías, el service worker en un origen publicado ni Safari/iOS real. No hay sincronización remota. El catálogo base es una selección de productos habituales, no un inventario exhaustivo ni una fuente de precios de supermercado.

---

## Historial de versiones anteriores

## Corrección de marcación · 6.8 (revisión interna 1)

El amarillo queda reservado a posibles packs pendientes de leche, agua y yogures. Las dudas generales del OCR se muestran en gris y los errores de cálculo en rojo; ambos permanecen en el filtro de avisos. La identificación se basa en el nombre del producto y una lista conservadora de variantes. Si una marca o abreviatura desconocida impide identificarlo, corrige el nombre. Se conserva la versión visible 6.8 y se renueva la caché de instalación.

# AldeoMarket 6.8 · Essential Edition

## Actualización
1. Exporta una copia de seguridad desde Ajustes antes de actualizar.
2. Descomprime el ZIP y sustituye todos los archivos en la raíz del mismo repositorio GitHub Pages. Mantén la misma URL.
3. Confirma los cambios y, después del despliegue, vuelve a abrir la aplicación. La caché pasa a `aldeomarket-v6.8.0`. No borres los datos del navegador.

## Novedades
- Pack Focus: solo leche, agua y yogures (nombres en castellano y catalán) muestran el selector de formato en Compra y Favoritos, la conversión manual, los avisos amarillos y las sugerencias de formatos de AldeoVision. Se reconocen las familias por nombre normalizado; si el OCR no identifica bien el alimento, corrige su nombre. No se considera leche condensada, agua oxigenada o productos similares como packs de leche/agua.
- Compra individual o pack configurable. Atajos de tamaños habituales según el alimento en el lector; se mantiene el tamaño personalizado. Los importes de los tickets no se alteran al convertir cantidades.
- Los datos históricos y las cantidades reales de otros alimentos se mantienen. Las cantidades explícitas del ticket (por ejemplo 12 huevos) siguen siendo válidas; no activan el flujo de packs. Al editar un producto no elegible, se mantiene su cantidad real y deja de tener formato de pack. No se purgan formatos antiguos almacenados; no se sugieren para otras familias.
- Nueva identidad: logotipo aportado por el usuario, símbolo en cabecera, iconos de instalación iOS/PWA, favicon y versión maskable con margen seguro. El logotipo completo se incluye como `brand-logo.png`. Ajustes visuales de contraste, espaciado, foco y pantalla estrecha; modo oscuro mantenido.
- Se conserva la arquitectura y el lector 6.7 (giro, recorte, perspectiva manual, OCR multipasada, evidencias, memoria y relectura de zonas), gestión de gastos y tickets, despensa y AldeoYield. AldeoMeal permanece pausado tal como en 6.7.

## Verificación realizada
- Sintaxis de todos los scripts con Node.
- Chromium a 390 px de ancho con HTML y scripts cargados localmente y almacenamiento simulado: formulario dinámico, dos packs de ocho yogures, dos packs de seis litros, edición del pack, cambio de familia sin pérdida de cantidades, lector de texto Lidl (8 productos, descuento de 1,02 €, total 25,26 €, únicamente leche resaltada), conversión de leche a seis litros sin alterar el importe, cambio de familia en revisión y logo visible. Sin errores JS en estas pruebas.
- No se ha ejecutado OCR sobre fotografías en esta actualización, ni probado en Safari/iPhone o desplegado en GitHub Pages. La actualización de los iconos instalados depende de la caché de iOS; exporta una copia antes de reinstalar el acceso directo si fuese necesario.

---

## Historial de versiones anteriores

# AldeoMarket 6.7 · AldeoVision Max

Actualización desde 6.6: subir todos los archivos a la misma raíz. Se conserva aldeomarket-v1; caché v6.7.0. Exporta copia antes.

- Preparación fotográfica: giro 90°, inclinación fina, recorte manual/sugerido, avisos heurísticos de calidad. Comprueba bordes. Corrección de perspectiva manual con cuatro esquinas; no hay detección automática fiable de los vértices.
- OCR rápido o profundo (cuatro pasadas y tramos solapados en tickets largos). Solo une tramos si coinciden líneas; alternativas visibles. Primer uso requiere internet para descargar Tesseract y modelos.
- Evidencia de coincidencias, auditoría aritmética si existe precio impreso, revisión manual, filtro de avisos. No es probabilidad de precisión.
- Relectura selectiva con recorte manual o coordenadas OCR disponibles; cambios explícitos, nunca automática.
- Memoria explícita de formatos por comercio y texto; sugerencias sin modificar precios. Comparativa histórica de precios comparables de los propios tickets.
- AldeoMeal sigue pausado. La foto y los candidatos no se guardan; la memoria de formato sí en los datos locales.

# AldeoMarket 6.6 · Pack Focus

## Actualizar desde 6.5
Exporta una copia de seguridad desde la aplicación. Descomprime este ZIP y sube los 15 archivos a la raíz del repositorio GitHub existente; sustituye los anteriores y pulsa Commit changes. La URL y la clave de almacenamiento `aldeomarket-v1` se mantienen. Nueva caché `aldeomarket-v6.6.0`. Cierra y vuelve a abrir la app tras el despliegue si aún ves 6.5. No borres los datos del navegador.

## Cambios 6.6
- Inicio y Despensa: sin panel AldeoMeal, temporizadores ni avisos de comida. Los datos históricos no se eliminan ni se revierten. Si importaste eventos de calendario externos, debes eliminarlos en el calendario manualmente.
- Sin tarjeta de reserva de carne ni días de consumo en Inicio y Despensa. La calculadora queda como herramienta opcional en Más; conserva el peso individual de todos los alimentos.
- AldeoPack: las líneas de posibles multipacks se marcan en amarillo suave (ocre oscuro en modo oscuro) y muestran un aviso textual y un contador. Reconoce palabras de formato, cantidades impresas y un diccionario de productos frecuentes en castellano y catalán. No adivina cantidades por precio ni cambia importes.
- Abre una línea amarilla y confirma la cantidad actual o indica número de packs, unidades por pack y unidad real. Accesos rápidos a tamaños frecuentes, cálculo de cantidad y precio por unidad. El amarillo desaparece tras verificar. Los casos no detectados mantienen la conversión manual. El aviso es orientativo: no bloquea guardar tickets incompletos; revisa especialmente las cantidades antes de añadir existencias. Los productos vendidos al peso no se resaltan solo por pertenecer a una familia habitual de packs.
- Mantiene las cuatro pasadas OCR, el registro de peso neto, merma y los datos existentes. Historial de limpieza accesible desde Más.

## AldeoYield
En Despensa, pulsa el icono de gráfico junto al alimento (peso neto y merma). Introduce gramos limpios del lote restante. Se guardan gramos brutos, netos, merma, rendimiento, coste del lote si se conoce y fecha. Se conserva el gasto original y el coste del lote aprovechable, ajustando solo el peso. Una limpieza por lote; si necesitas separar partes, crea lotes separados antes. No es una estimación automática de rendimiento ni una conversión crudo/cocido. El historial de limpieza se conserva al eliminar tickets, igual que el de consumo. La calculadora opcional usa la clasificación existente (marca Carne).

## AldeoVision Precision
Hasta cuatro pasadas OCR: original, contraste, segmentación alternativa (o recorte Bonpreu/Esclat) y binarización adaptativa. Fusión conservadora: coincidencia de texto original normalizado sin duplicados, votos de dos lecturas distintas como mínimo, sin empeorar el descuadre económico; recuperación de una línea observada y corroborada que cubra exactamente el importe faltante. Los resultados requieren revisión: cuadrar el total no garantiza exactitud. Las lecturas alternativas son originales y sustituir la revisión por una de ellas puede descartar las fusiones. Primera carga del motor Tesseract externo requiere internet. Cuatro pasadas pueden tardar más y consumir más memoria. No incluye todavía enderezado de perspectiva, PDF, múltiples fotos ni confianza calibrada.

## Pruebas
Chromium con almacenamiento simulado: lote de 2 kg a 1,3 kg (65 %, merma 700 g), coste original conservado, consumo mixto 200+100 g, prevención de duplicados, registro cero, historial, generación ICS y análisis de texto de ticket Lidl (8 líneas, descuento 1,02 €, total 25,26 €), fusión de cantidad con lecturas textuales simuladas. Regresión de packs, compras parciales, eliminación de tickets y conservación de otros gastos. Pendiente: OCR de fotografía real, avisos y calendario en iPhone, actualización de caché en GitHub Pages.

---
## Documentación de versiones anteriores

# AldeoMarket 6.4 | SmartView Edition

Actualización sobre 6.3. Sube los 13 archivos del ZIP a la raíz del mismo repositorio GitHub Pages (incluido `smart64.js`). Conserva la URL, la clave de almacenamiento `aldeomarket-v1` y el esquema de datos. Exporta una copia antes de actualizar. La caché de la PWA cambia a 6.4.0; abre con conexión tras el despliegue y vuelve a abrir si aún aparece 6.3. No borres los datos de Safari.

## Revisión compacta de tickets

- Tras leer un ticket, los artículos aparecen plegados: nombre, cantidad, estado de revisión, importe neto y ahorro si procede. Pulsa la cabecera para desplegar o cerrar cada ficha. Puedes expandir o minimizar todos a la vez. Los campos conservan sus valores al plegarse. Las modificaciones de nombre, cantidad, importe y descuento actualizan la cabecera. Una línea nueva introducida manualmente se abre para editarla.
- Sigue disponible toda la edición anterior: cantidad verificada, formato de packs, categoría, equivalencias, exclusión y registro parcial.
- Para un producto sin vincular, **Añadir a mi lista (pendiente)** lo incorpora inmediatamente como próxima compra. Si ya existe un pendiente equivalente por nombre normalizado, no se añade otro. Si la cantidad no está verificada, crea 1 ud. sin precio inicial; revisa la cantidad en Compra. Si está verificada, usa la cantidad real y el importe neto como estimación. No se crean gasto ni existencias por esta acción, y el producto permanece pendiente al confirmar el ticket actual. No se vincula automáticamente en Actualizar resumen y coincidencias para ese borrador. Puedes vincularlo manualmente si cambias de intención. La acción es independiente del ticket: limpiar, excluir o eliminar el ticket no borra el pendiente creado.
- La opción existente **Añadir a mi lista como comprado al guardar el ticket** conserva su comportamiento y requiere confirmar cantidades. El botón de envío a pendientes desactiva esa opción para el artículo y otras líneas sin vincular del mismo producto en el borrador. No se duplica el gasto del ticket.
- Pruebas en Chromium con almacenamiento simulado: vista plegada por defecto, expansión individual y masiva, actualización de importe neto, alta de pendientes con cantidad conocida/desconocida, prevención de duplicados, confirmación del gasto sin marcar los nuevos pendientes y alta manual desplegada. Regresión 6.3: packs, compra parcial, borrado de tickets antiguos y conservación de otros registros. No se ha probado OCR fotográfico, instalación/actualización real de la PWA ni Safari en iPhone.

---

## Manual histórico de la 6.3 y anteriores

# AldeoMarket 6.3 | SmartPack Edition

Actualización directa sobre el ZIP 6.2. Conserva la clave local `aldeomarket-v1`, el formato JSON de copia de seguridad y la identidad de la PWA. El ZIP tiene 12 archivos, incluido el nuevo `pack63.js`. Exporta primero una copia de seguridad (Ajustes → Exportar), descomprime y sube todos los archivos a la raíz del repositorio GitHub Pages existente, sin cambiar la URL. Confirma los cambios y abre la app con conexión tras el despliegue. Si ves la 6.2, cierra y vuelve a abrir. No borres datos de Safari ni desinstales la PWA para actualizar.

## Packs configurables

- Compra → Añadir alimento o Editar (también Favoritos y Catálogo → Añadir a compra). Elige formato individual/a granel o pack de 2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 18, 20, 24, 30 o personalizado. Introduce número de packs enteros. La unidad define el contenido real: ud., kg, g, L o ml; para ud. se usa una unidad por pieza, para otras unidades indica cantidad por pieza. Ejemplo: 2 packs de 8 yogures = 16 ud.; 2 packs de 9 briks de 1 L = 18 L.
- Opcionalmente introduce el precio de un pack y pulsa Calcular precio total. El campo de precio total sigue siendo editable. Si cambias cantidades posteriormente, revisa el importe o recalcula. La vista muestra el total de unidades, precio por pack y por unidad. Usar último precio del catálogo compara la cantidad real y la unidad verificada. Los formatos se conservan al guardar favoritos.
- El almacenamiento interno utiliza cantidad real, con metadatos de formato adicionales para la lista. La despensa y sus consumos operan con cantidad real. Para registrar compra parcial, la cantidad restante queda pendiente; si ya no equivale a packs completos, se muestra como cantidad individual para no inventar un formato. Los registros anteriores se conservan, sin asumir tamaños de paquetes desconocidos.
- En el lector de tickets, abre Convertir cantidad de packs dentro del producto, introduce el número de paquetes, piezas por paquete, unidad real y contenido por pieza, y pulsa Aplicar formato. Esto verifica la cantidad, no cambia el importe. No se presume que el formato comprado sea idéntico al previsto en la lista. Revisa siempre el envase o ticket original; no se han añadido reglas de OCR automáticas nuevas.

## Eliminar ticket completo

- En Gastos o Escanear compra, baja a Mis tickets. Pulsa la papelera junto al ticket, o Ver → Eliminar ticket completo. Se permite cualquier ticket activo o anulado, incluidos antiguos sin transacción reversible. Revisa comercio, fecha, importe y efectos, y confirma definitivamente.
- Se borra el ticket, sus líneas de historial de precios y los gastos vinculados por identificador. Se recalcula el mes correspondiente, sin cambiar el límite mensual. No se tocan otros tickets o gastos manuales. El catálogo/diccionario mantiene las fichas y equivalencias ya aprendidas; el historial de precios se calcula sin el ticket eliminado.
- Por defecto se eliminan los lotes restantes vinculados. Marca Conservar existencias para conservarlos como lotes independientes. No se reconstruye ni elimina el consumo ya registrado. Los productos que aún estén vinculados y ya existían en la lista vuelven a pendientes; los añadidos exclusivamente por el ticket se eliminan si se conoce su procedencia. Los antiguos sin metadatos de procedencia se conservan pendientes. Las líneas ya desvinculadas por el usuario no se alteran. Los precios automáticos pendientes se revisan cuando se puede identificar de forma conservadora que proceden del ticket eliminado; las ediciones manuales se respetan. Si se había modificado el precio manualmente o no se conoce la procedencia, puede ser necesario revisarlo.
- La operación es definitiva. Exporta copia de seguridad si puedes necesitar restaurar el ticket. Sustituye la antigua anulación restringida al último ticket. Las secciones históricas de este manual describen versiones previas.

## Pruebas 6.3

Chromium, con HTML y scripts cargados en memoria y localStorage simulado: alta, edición, favoritos, 2 × 8 yogures a 2,40 €/pack (16 unidades, 4,80 €), traspaso a despensa y gasto, pack de 9 L, conversión de 2 × 6 en revisión, eliminación de un ticket anterior sin afectar otro posterior, opción de conservar stock, persistencia serializada, conciliación parcial de 16 unidades previstas frente a 6 compradas y eliminación de una compra imprevista vinculada. Sin errores JavaScript en estas pruebas. Pendiente validación en iPhone real, OCR de imagen, instalación/despliegue y actualización de caché real. Se mantiene la funcionalidad anterior, pero no se ha ejecutado una regresión exhaustiva de todos los módulos.

---

# AldeoMarket 6.2 | RealPrice

Actualización sobre la 6.1 original. Mantiene la clave local `aldeomarket-v1`, formato de copias y los diez archivos originales. Exporta una copia antes de actualizar; descomprime y sustituye los diez archivos en el repositorio existente, sin cambiar su URL.

## Novedades 6.2

- Reconoce descuentos directos (Desc., DTO, DTE, Descompte, descuentos con nombre de producto, promociones explícitas 2x1, 3x2 o segunda unidad), incluidos importes con signo final. Los cupones generales o vínculos no identificables se mantienen como ajustes separados y pueden asignarse manualmente a un producto. No convierte el ahorro resumen después del TOTAL en otro descuento.
- En el lector, edita el descuento negativo y consulta el importe pagado y precio por unidad verificada. El catálogo conserva precio de referencia y precio pagado; los descuentos generales se distribuyen contablemente entre las líneas, no se confunden con el descuento directo. Las estimaciones futuras usan el precio de referencia, no una oferta garantizada.
- Desmarcar un artículo comprado mediante ticket lo convierte en una nueva entrada pendiente: el ticket, gasto y despensa históricos se conservan. Marcarlo y registrar una nueva compra supone que realmente se ha comprado de nuevo. Desmarcar todos funciona también con líneas vinculadas. La anulación conservadora del ticket puede quedar bloqueada si se ha cambiado la lista o despensa desde su registro.
- El panel de inicio y Gastos comparten selector de mes; al registrar un ticket se selecciona su mes real. El límite mensual configurado permanece constante. Al recargar, se selecciona el mes actual por defecto.
- Se mantienen los tickets parciales y registro de solo gasto de la 6.1. La suma final debe coincidir con el total abonado; no se inventan productos. Las cantidades no impresas deben comprobarse antes de almacenar o calcular un precio por unidad.

## Comprobaciones

Prueba en Chromium con el HTML y scripts cargados en memoria, almacenamiento simulado: transcripción del ticket Lidl 31/10/2026 (8 líneas; total 25,26 €, boniato 3,18 - 1,02 = 2,16 €, 1,276 kg), guardado en octubre, saldo 94,74 € para límite 120 €, desmarcado sin modificar gasto, noviembre independiente. Ejemplo sintético con descuento nominativo y cupón general. No se ha probado OCR de imágenes en Safari/iPhone ni la publicación o actualización de caché en el repositorio real.

---

# AldeoMarket 6.1 | Ticket Flexible

## Actualizar desde 6.0
1. Ajustes → Exportar copia JSON. Guárdala fuera de GitHub.
2. Descomprime y sube los diez archivos de aplicación (todos excepto README.md) a la raíz del mismo repositorio. Commit changes.
3. Abre la aplicación con internet. Si sigue apareciendo 6.0, cierra y vuelve a abrir después del despliegue. Se conserva la clave local aldeomarket-v1; no borres Safari ni desinstales.

## Novedades de 6.1
- Guardar ticket parcial: si la suma de productos y ajustes es inferior al total pagado, ya no hay que marcar una casilla. El diálogo final informa de la diferencia y solicita confirmación. Se conserva el total real pagado en el mes correspondiente. La diferencia es gasto sin desglosar (Otros), nunca un producto ni un precio inventado.
- Excluir un producto en revisión: no se añade a lista, despensa, catálogo ni historial de precios. Si tenía descuento directo, se excluye el importe neto. El total pagado no cambia automáticamente. En Productos excluidos puedes recuperar cualquier línea antes de guardar, con sus datos y coincidencias. La exclusión no borra artículos de tu lista de compra preexistente.
- Guardar solo gasto: permite registrar el total incluso sin productos reconocidos o cuando la suma reconocida supera el total. No actualiza lista, catálogo, precios ni despensa. Si quieres guardar productos y la suma supera el total, corrige sus importes o excluye líneas antes de confirmar.
- Introducir ticket manualmente: permite abrir el resumen incluso si el OCR no recuperó nada. Comercio, fecha real no futura y total pagado siguen siendo obligatorios. Si hay productos con datos o coincidencias incompatibles, corrígelos, desvincúlalos, exclúyelos o utiliza Guardar solo gasto.
- Mantiene la protección contra duplicados, el presupuesto configurado, la anulación conservadora y el escáner 6.0. No se guarda ningún gasto sin confirmación. El editor avanzado conserva su funcionamiento anterior; usa el lector principal para el guardado flexible.

## Pruebas de 6.1
Node: sintaxis de todos los scripts; cuatro transcripciones de tickets y regresión con textos OCR previamente extraídos de Esclat; conciliación de importes, compras parciales, extras, comparación, duplicados y anulación. Pruebas nuevas: exclusión y recuperación de líneas, guardado de Esclat por 43,28 EUR tras excluir 5,73 EUR, Lidl por 25,26 EUR excluyendo boniato con descuento neto 2,16 EUR, ticket recortado de 90,15 EUR con 32,52 EUR sin desglosar, exclusión total de productos, modo solo gasto y rechazo de importes excesivos en modo de productos. No se ha probado la interfaz ni la cámara en un iPhone real. No incluye fotografías ni datos personales.

## Referencia de 6.0 y versiones anteriores
# AldeoMarket 6.0 | AldeoVision Intelligence

## Actualizar desde 5.2
1. Ajustes → Exportar copia JSON. Guárdala en Archivos, no en GitHub.
2. Descomprime el ZIP y sube los diez archivos de aplicación (todos excepto README.md) a la raíz del mismo repositorio: index.html, intelligence.js, pro.js, ticket5.js, products52.js, vision6.js, sw.js, manifest.webmanifest, icon-192.png e icon-512.png. Commit changes.
3. Abre con internet y vuelve a abrir la app tras el despliegue. Mantén el mismo enlace. La clave de almacenamiento sigue siendo aldeomarket-v1. No borres Safari ni desinstales para actualizar. Los datos históricos no se renombran masivamente.

## Novedades 6.0
- AldeoVision: hasta tres lecturas locales de cada foto: imagen original, escala de grises/contraste y segmentación alternativa. Si reconoce la cabecera de captura digital Bonpreu/Esclat, intenta además recortar su zona de productos en la tercera pasada. El recorte es una heurística; si no se ajusta al formato, puedes elegir otra lectura. Elige la interpretación con mejor conciliación de importes y recuento, sin crear importes para cuadrar. No combina líneas de distintas pasadas indiscriminadamente.
- AldeoRecovery: corrige errores frecuentes de OCR de unidades (/xg, /k9), multiplicadores y separadores decimales y conserva líneas de pesos en el producto anterior o en la etiqueta precedente. No garantiza recuperar texto ilegible. Puedes revisar lecturas alternativas o pegar el texto de iPhone. Los perfiles Bonpreu/Esclat, Lidl y bonÀrea aprovechan los formatos de ejemplo; Mercadona, Consum y comercios desconocidos usan la gramática general, pendiente de validar con sus tickets reales.
- AldeoClean: nombres genéricos de productos conocidos, diccionario de marcas y abreviaturas y equivalencias que aprende al confirmar. Conserva variantes de producto (entera, semi, desnatada, etc.). Las marcas desconocidas pueden necesitar corrección manual. El texto original está plegado en cada producto para revisar. Los nombres nuevos se guardan normalizados; no se fusionan ni se borran automáticamente los registros históricos.
- AldeoCheck: líneas, suma, diferencia y recuento estimado frente al impreso (si lo hay). El recuento es orientativo: los paquetes y productos al peso pueden contabilizarse de manera diferente según la tienda. Una suma correcta no garantiza que todo el texto sea correcto. Revisa cantidades y nombres antes de confirmar.
- AldeoCompare: Más → Comparar supermercados. Agrupa los últimos precios históricos antes de descuentos por nombre genérico y unidad comparable (kg o L); muestra fecha y precio efectivo cuando difiere. No compara formatos por unidad ni precios actuales de tienda.
- Mantiene el presupuesto, las compras parciales, las compras imprevistas, la despensa, el catálogo, recetas e historial de 5.2. Los gastos se registran únicamente al confirmar.

## Validación 6.0
- Foto real Bonpreu/Esclat: Tesseract de escritorio, dos lecturas (original y recorte ampliado), pasadas al nuevo parser JS; 20 líneas, 26 artículos estimados, 43,28 EUR, diferencia cero. No es una prueba del OCR web de Safari ni del recorte automático exacto. No se ha ejecutado la interfaz en un iPhone real.
- Node: cuatro transcripciones originales; compras parciales; extras; gasto mensual; duplicado; anulación; recuento; equivalencias genéricas; comparador por litro con datos sintéticos. Verificación sintáctica de todos los JS.
- No se incluyen fotos originales ni datos personales. Motor OCR Tesseract.js gratuito; descarga inicial de recursos requiere internet y el uso fuera de línea depende de caché. No requiere API de pago. La lectura sigue siendo heurística y puede cometer errores.

## Escáner principal (funciones conservadas)
- Escanea o pega texto de iPhone. Solo aparecen productos con cantidad, unidad e importe de línea. Los descuentos directos aparecen dentro del producto, con precio neto. Los datos de pago, IVA, bolsas de caja y aparcamiento no aparecen como productos. Los cargos reales excluidos se mantienen en el total como otros ajustes.
- Distingue líneas de producto, unidades verificadas y cantidades por comprobar; si existe un recuento impreso, lo muestra por separado. No suma kilos con litros ni supone que un precio de leche corresponde a cierta cantidad de briks. Puedes corregir nombres, cantidades, unidades, importe y quitar falsos positivos.
- Compara con la lista actual (también artículos marcados manualmente pero aún sin ticket). Coincidencias exactas normalizadas o equivalencias aprendidas se preseleccionan; las aproximadas se sugieren, no se aceptan automáticamente. El diccionario inicial usa los cuatro ejemplos y traduce términos frecuentes en catalán/castellano. Selecciona manualmente una opción si el nombre está abreviado. Se aprende una equivalencia por comercio al confirmar. No vincules variantes o formatos distintos si no son equivalentes. Las marcas conocidas se normalizan en 6.0.
- Productos imprevistos: marca Añadir a mi lista como comprado en los que desees incorporar. Los restantes se registran como compra real pero no se añaden a la lista. Todos los productos confirmados alimentan el historial; solo cantidades verificadas y comparables generan precios unitarios. Elige si actualizas despensa.
- Conciliación: cantidades compatibles compradas se suman por entrada de lista. Si compras menos, se conserva una línea pendiente con la diferencia y otra comprada vinculada al ticket. Si compras más, la línea comprada recoge la cantidad real. Si las unidades no son comparables, corrige o desvincula. No se duplica el gasto al cerrar la lista.
- Comprueba comercio, fecha real y total. Si el documento es un pedido, confirma solo después de pagar. Si falta parte del ticket, la diferencia positiva solo se registra como gasto sin desglosar si la autorizas. La pantalla muestra el presupuesto antes y después de confirmar; no cambia tu límite mensual. Bloquea tickets idénticos y avisa de otros tickets con la misma fecha, comercio y total.
- El editor avanzado y el historial siguen accesibles desde el desplegable inferior. No vuelvas a importar allí un ticket ya confirmado. Se conserva la anulación transaccional del último ticket siempre que los registros no hayan cambiado.

## Pruebas y límites
Pruebas Node con transcripciones de los cuatro ejemplos: Esclat (20 líneas, 43,28 €), Lidl (8 líneas, 25,26 € con descuento), papel (28 productos visibles y cargos excluidos; total 90,15 € con información faltante), bonÀrea (4 líneas, 56,78 €). Se ha comprobado la compatibilidad de unidades, el rechazo de una sugerencia de leche semidesnatada para leche entera, una compra parcial y la contabilización de imprevistos en el presupuesto. Las pruebas de esta sección se realizaron en 5.2; consulta arriba las nuevas pruebas de 6.0. El lector usa heurísticas y puede cometer errores; revisa antes de confirmar. No hay API de pago; primera carga OCR necesita internet. Las fotos originales y datos personales no se incluyen.

## Referencia de la gestión económica anterior
# AldeoMarket 5.0 | Ticket Engine + Budget Live

## Actualización desde 1.0, 3.0 o 4.0 (GitHub Pages)
1. En tu aplicación actual, Ajustes → Exportar. Guarda el JSON en Archivos, fuera de GitHub.
2. Descomprime el ZIP. En tu repositorio existente `aldeomarket`, Code → Add file → Upload files. Sube los ocho archivos de la app a la raíz: `index.html`, `intelligence.js`, `pro.js`, `ticket5.js`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`. Este README es opcional.
3. Commit changes. Mantén el mismo repositorio, rama, URL y configuración de Pages. Tras el despliegue, abre con conexión, cierra por completo y vuelve a abrir si aún ves 4.0. No borres datos de Safari ni desinstales para forzar la actualización.
4. Comprueba la lista, despensa, gastos, favoritos y tickets anteriores. Si faltan, Ajustes → Importar la copia (sustituye datos). Se mantiene la clave `aldeomarket-v1`; la migración añade campos y no altera intencionalmente los registros previos. El catálogo se construye a partir de los nombres existentes y se guarda con la siguiente operación de escritura.

## Novedades 5.0
- Motor de lectura con reglas para Esclat/Bonpreu, Lidl, bonÀrea y tickets de papel: decimales con coma o punto, cantidades en líneas separadas, pesos NET X, EUR/kg, abreviaturas bilingües, cantidades por envase y columnas de pedido. Diccionario inicial de nombres, editable mediante las equivalencias de cada comercio. No se deduce volumen de una línea como LLET SENCERA si no consta.
- Reconocimiento local OCR en español, catalán e inglés. Necesita conexión para cargar el motor y modelos; si no funciona, usa Texto en vivo del iPhone y pega el texto. No se envían fotos a una API de IA. La precisión OCR depende de la imagen.
- El presupuesto de Inicio muestra gasto real, límite (100 € por defecto si es una instalación nueva), saldo o exceso, barra de progreso y referencia diaria para el resto del mes. No cambia el límite configurado: recalcula lo disponible tras confirmar el ticket. Los tickets históricos van a su mes. No se guarda dinero por solo leer una foto.
- Descuento directo de línea (ej. Desc. en Lidl): se asigna a su producto anterior cuando corresponde. Los globales se prorratean. Catálogo conserva precio antes de descuento y muestra precio neto cuando difiere; las estimaciones de futuras compras siguen usando el precio antes de descuento.
- Un ticket con diferencia positiva exige corregirlo o pulsar Registrar diferencia sin desglosar y confirmar el total real pagado. Esa diferencia se registra en Otros y no crea productos, existencias ni precios. Los tickets idénticos ya confirmados se bloquean; compras distintas con igual fecha/comercio/total requieren confirmación adicional. Si hay gastos manuales ese día, comprueba que no se registraron antes.
- Resumen de pedido: no acredita pago. Introduce fecha real de pago (no futura), revisa importes definitivos y confirma solo después de pagar. Los pesos aproximados de carne se mantienen como paquetes y no se añaden automáticamente a despensa. Los pedidos no se registran por adelantado.
- Pruebas con transcripciones de cuatro formatos: Esclat 43,28 € (20 líneas), Lidl 25,26 € (8 productos + descuento), papel recortado 57,63 € visibles frente a 90,15 € impresos, bonÀrea 56,78 € (4 líneas). Las imágenes originales y datos personales no se incluyen. Se verificó la lógica de importación, descuento, meses, descuadre, exclusión de catálogo y anulación con Node. No se ha probado el OCR fotográfico ni la interfaz en un iPhone real.

## Escanear e importar
Inicio → Escanear ticket. Fotografía o elige una imagen; se procesa localmente por Tesseract.js. La carga inicial del motor y modelos externos requiere conexión y no se garantiza OCR sin conexión. Alternativa: copia Texto en vivo de iPhone o pega texto y pulsa Interpretar. También se pueden introducir líneas manualmente.
- Comprueba comercio y fecha; si cambias comercio, pulsa Aplicar equivalencias del comercio. Cada línea conserva el texto original y permite seleccionar ficha, corregir nombre o aceptar una sugerencia. Las coincidencias aproximadas no se aceptan automáticamente. Tras confirmar, la equivalencia queda asociada al comercio. Las equivalencias globales de v3 se usan como sugerencias, no reglas automáticas. No mezcles marcas o formatos distintos si no quieres comparar sus precios.
- Verifica cantidad, unidad, categoría, importe y total. No se conoce siempre el peso/volumen desde una abreviatura. Si el ticket dice seis unidades de botellas de un litro, puedes registrar 6 L si has comprobado el volumen. Los precios solo son comparables por la misma unidad normalizada (kg, L, unidad, paquete, bote). Los descuentos se introducen con importe negativo. Los descuentos globales se distribuyen proporcionalmente para el coste de lotes y gastos; el precio comparable de línea no incluye descuentos globales.
- Revisa el presupuesto previsto. Confirmar actualiza gastos del mes de la fecha del ticket, lotes seleccionados, historial, favoritos y precios de lista pendiente para la misma unidad. Las existencias antiguas conservan su coste de compra. La lista solo se vincula automáticamente si nombre, cantidad y unidad verificada coinciden; al cerrar la lista no se duplica gasto ni stock de las líneas vinculadas. Si ya registraste manualmente la misma compra, cancela y elimina/corrige antes el gasto manual; el sistema avisa de gastos manuales del mismo día pero no puede identificar inequívocamente todos los duplicados.
- La anulación y reapertura solo se permite para el último ticket activo de v4 o v5 si todos sus registros afectados siguen idénticos (incluidos lotes, lista, gastos y favoritos). No se borran cambios posteriores. Se conserva la constancia del ticket anulado y las equivalencias aprendidas. Los tickets de v3 no tienen información reversible; no se anulan automáticamente. Los gastos vinculados están protegidos frente a edición/borrado ordinario.

## Herramientas nuevas (Más)
- Catálogo: ficha por nombre normalizado, marca/formato, código de barras, mínimo de existencias, último precio, rango, promedio histórico simple, compras e intervalo medio de compra si hay al menos tres fechas distintas. Nombre estable para preservar el historial. Para diferenciar dos formatos/marcas usa nombres distintos. Añadir a compra calcula el precio con el último precio comparable. En alta/edición de compra/favorito también hay botón para usar precio del catálogo. Los datos de los productos desconocidos no se descargan de bases externas.
- Diccionario: añade, edita y elimina equivalencias por comercio. La aplicación aprende reglas solo tras confirmación. Si eliges una sugerencia incorporada, la ficha se crea en memoria, y queda persistida en el siguiente guardado.
- Código de barras: búsqueda o asociación manual EAN/UPC; foto con BarcodeDetector si disponible y ZXing Browser 0.1.5 como alternativa de CDN (requiere conexión inicial). La imagen se procesa en el navegador; no hay catálogo online ni garantía de compatibilidad con todas las cámaras/iPhone.
- Reposición: configura mínimos por producto y unidad en fichas. La propuesta descuenta stock y cantidades pendientes de compra compatibles, y permite seleccionar cuáles añadir. No realiza pedidos.
- Recetas: elige ingredientes del catálogo, cantidades, raciones y notas. Calcula coste con los últimos precios observados y macros con tus fichas por 100 g (solo ingredientes en peso). Si faltan datos, se marca incompleto. Consumir raciones descuenta de forma conjunta los lotes de caducidad más próxima y registra el coste de adquisición conocido; si falta stock, no modifica nada. No es un gasto nuevo. La función no verifica seguridad alimentaria.
- Planificador: programa recetas por fecha y comida; no descuenta reservas hasta que registres el consumo. Vista de próximas comidas. 
- Simulador: lista de compra o cesta temporal, con precios recientes por tienda y cobertura de líneas. Las cestas incompletas no son directamente comparables. Precios históricos, no en tiempo real; sin transporte ni descuentos futuros.
- Balance: gastos y presupuesto, comparación con mes anterior, gastos por categoría/comercio, alertas de subidas, mejores precios, proteína/kcal por euro a partir de precio por kg y fichas nutricionales, consumo registrado. Informe mensual imprimible: usa Imprimir / guardar PDF; en iPhone utiliza la vista de impresión y Compartir → guardar en Archivos si está disponible. No genera un archivo PDF directamente por biblioteca. 
- Congelador y nutrición de v3 siguen disponibles. El precio de reposición usa peso bruto; el coste del lote puede reflejar rendimiento comestible configurado. El cálculo de proteína por euro no descuenta huesos automáticamente.

## Privacidad y límites
Base local sin cuenta ni servidor. No hay sincronización entre dispositivos ni cifrado de los datos. No subas copias ni fotos a un repositorio público. El navegador puede borrar datos o quedarse sin cuota; exporta copias JSON periódicamente. La app no incluye servicios de pago, pero descarga dependencias OCR/lector de barras desde CDN cuando se solicitan. El service worker incluye los archivos de aplicación; OCR/código de barras pueden requerir internet. No borres datos de navegador para actualizar.

## Pruebas realizadas
Node: sintaxis JavaScript. Chromium con HTML incorporado, diálogo de prueba y localStorage simulado: render de todas las secciones, persistencia mediante serialización, conservación de datos antiguos, importación ficticia 13,38 €, precio pendiente/favorito actualizado a 2,99 €/kg, lote anterior sin cambio de coste, equivalencia por comercio, anulación con restauración, bloqueo de anulación después de consumir stock vinculado, coste de receta y descuento de existencias. Las pruebas no verifican instalación real, service worker, OCR o ZXing desde CDN con fotografías reales, ni impresión en iOS. Usa primero datos de prueba o haz copia y restaúrala después. 

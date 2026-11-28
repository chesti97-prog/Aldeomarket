# AldeoMarket 3.0 · Aldeo Intelligence

Actualización de AldeoMarket 1.0, con su misma identidad visual y clave de almacenamiento `aldeomarket-v1`. No requiere una cuenta nueva, un servidor propio ni una API de pago.

## Actualizar en GitHub Pages

1. Abre la app antigua desde el mismo iPhone que utilizas habitualmente. Ajustes → Exportar. Conserva el JSON en Archivos (no lo subas a GitHub).
2. Descomprime este ZIP. En el repositorio **aldeomarket** que ya utilizas, abre Code → Add file → Upload files. Sube los seis archivos de la aplicación directamente a la raíz: index.html, intelligence.js, sw.js, manifest.webmanifest, icon-192.png e icon-512.png. README.md es opcional.
3. Commit changes. Mantén la misma rama, URL y configuración de Pages. Espera a que el despliegue se complete. Abre la app con internet, ciérrala completamente y vuelve a abrirla si aún ves la versión anterior. No borres los datos de Safari ni desinstales la app para forzar la actualización.
4. Comprueba que tu lista, gastos y despensa siguen ahí. Si no aparecen, usa Ajustes → Importar y selecciona la copia anterior (importar sustituye el contenido actual). La compatibilidad se ha probado con datos simulados de la versión 1.0, no en tu dispositivo.

## Leer un ticket

- Inicio → Escanear ticket. Puedes elegir una foto o abrir la cámara. El OCR usa Tesseract.js 5.1.1 en el navegador, español e inglés. La descarga inicial del motor y de los modelos requiere conexión a internet; la imagen se procesa localmente por el motor. No se garantiza OCR sin conexión. Si no funciona, usa Texto en vivo del iPhone para copiar el texto del ticket y pégalo en la caja de texto, o introduce líneas manualmente.
- Revisa el texto y cada producto: nombre, importe, categoría, cantidad, unidad, ubicación y caducidad opcional. No se pueden deducir siempre pesos ni unidades de los tickets. Marca como verificada únicamente una cantidad comprobada. Para productos con hueso, indica un porcentaje comestible apropiado a tu compra; no se inventa un rendimiento.
- Introduce el total impreso. El importador exige que la suma coincida al céntimo. Añade los descuentos con importe negativo. Los descuentos globales se distribuyen proporcionalmente para el presupuesto y coste de los lotes. El historial comparable conserva el precio de línea antes de descuentos globales.
- Confirma. El ticket se archiva, los gastos se registran por categoría, se añaden los lotes elegidos y se marcan las coincidencias por nombre en la lista. Al cerrar la lista, los productos asociados al ticket no vuelven a generar gasto ni stock. El detector avisa de tickets iguales o con el mismo comercio, fecha y total; puedes confirmar si de verdad son compras distintas. No detecta gastos que hayas introducido manualmente antes del escaneo.
- La foto reducida es opcional y ocupa espacio local; no es el original de alta resolución. Mantén tus originales donde prefieras. No importes tickets ficticios como gastos reales.

## Herramientas

Más → Tickets, Precios, Congelador, Nutrición. Historial de precios por kg/litro/unidad cuando se conoce la cantidad, comparación de últimos precios por comercio, mínimo histórico, previsión de gasto basada en media diaria, gasto por comercio, lotes con coste restante y tamaño de ración, fichas nutricionales manuales y cálculo por porción. Las correcciones de nombres en la revisión se recuerdan para tickets posteriores. Los precios no son en tiempo real; se basan en tus compras y en las unidades que hayas verificado. El coste nutricional es estimado y no descuenta huesos por sí solo.

## Datos y seguridad

Todos los registros se guardan en localStorage del contexto actual. No se sincronizan entre dispositivos y no se envían al repositorio. La app no cifra sus datos. No introduzcas datos de pago o personales innecesarios. El OCR carga código y modelos externos mediante CDN; no se usa un servicio OCR remoto. El navegador puede borrar datos y tiene límites de almacenamiento. Exporta copias JSON periódicamente; contienen también los tickets, las imágenes reducidas y las fichas. No subas copias ni fotos a un repositorio público. Los cambios posteriores manuales de existencias y gastos no alteran el ticket archivado, y no existe deshacer automático de tickets.

## Pruebas y límites

Sintaxis JavaScript comprobada con Node. Prueba de interfaz y lógica en Chromium mediante HTML incorporado y almacenamiento simulado: ejemplo de cinco líneas con descuento (13,38 €), conservación de datos anteriores, persistencia mediante serialización, importación, detección de duplicados, cierre de lista sin duplicar gastos, pantallas de nutrición y congelador. La navegación HTTP local fue bloqueada por el entorno, por lo que no se ha verificado service worker real, CDN/OCR con imágenes, instalación ni almacenamiento real en iPhone. Prueba la función con un ticket real revisando los resultados antes de confirmar.

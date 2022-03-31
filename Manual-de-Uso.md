# Consideraciones previas
* Para utilizar este módulo requieres una cuenta de OCA e-Pak con operativas prepactadas
* Antes de instalar el módulo necesitas tener el peso Argentino (ARS) como una de las monedas de tu tienda
* Las unidades de dimensión y peso de la tienda deben de estar configuradas correctamente (Menú **Localización** > **Localización**)
* Para usar el selector de sucursales de entrega en el checkout, es necesario tener instalados en tu tienda todos los estados de Argentina, sin haber cambiado ninguno de sus nombres y códigos
* El selector de sucursales de entrega en el checkout requiere haber registrado una Clave de API de Google Maps en la configuración del módulo 

# Problemas Comunes
## _"Parece haber un error en la Operativa OCA"_

Esto indica que hay conexión con el servidor de OCA, mas no están funcionando las cotizaciones en línea de esa operativa. La causa generalmente es una de las siguientes:
* hay un error en el número de referencia de la operativa
* hay un error en el Código Postal de Orígen
* hay un error en el CUIT
* el CUIT no es el mismo que está registrado en la cuenta de OCA

## _No aparecen los transportistas de OCA en el checkout_

La causa generalmente es una de las siguientes:
* algun producto del carrito tiene transportistas especificos asignados
* está habilitada la gestión avanzada de stock pero no se han asignado aún los transportistas a cada almacén

## _No me da los precios correctos de envío el módulo_

El módulo utiliza los pesos y dimensiones registradas en todos los productos para solicitar al webservice de Oca una cotización para la operativa seleccionada. En caso de que falte alguno de estos datos, o que falle la conexión al webservice, el módulo utiliza las configuraciones por defecto que tiene registradas, por lo que en estos casos no hay forma de que los precios arrojados por el módulo sean los correctos.

Antes de realizar la cotización, el módulo suma todos los volúmenes de los productos del carrito, y a ese total le agrega 1cm por lado para efectos de empaque. Esto se puede alterar, para aumentar o disminuir ese márgen extra, editando la constante PADDING del archivo _ocaepak/ocaepak.php_.

Los precios que devuelve el webservice en general no incluyen IVA, por lo que es necesario agregarlo directamente al transportista si el precio de envío del checkout no lo está reflejando. Así mismo, la configuración del módulo incluye la opción de agregar un costo adicional a las cotizaciones, para el caso donde por algún motivo el webservice tiende a dar más bajas las cotizaciones de la realidad.

Otro detalle es que el módulo guarda por cierto tiempo un cache de las cotizaciones realizadas, para que no se tenga que estar cotizando con el webservice varias veces un mismo carrito mientras no se le agreguen o quiten productos ya que cada cotización alenta la carga de la página. Por esto mismo, puede que haya veces donde el módulo refleje un precio anterior por unas horas, en los casos donde se actualicen los precios del webservice. Para limpiar este cache de cotizaciones, basta con limpiar el caché de Prestashop desde la sección _Parámetros Avanzados > Rendimiento_.
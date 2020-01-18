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

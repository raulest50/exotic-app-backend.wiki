# Ciclo de vida de una Orden de Producción (Plan-to-Produce)

En la manufactura de cosméticos y productos capilares, la orden de producción es el documento central para gestionar la fabricación de un lote de producto terminado. Una orden de producción especifica qué producto fabricar, en qué cantidad, dónde (planta/línea) y con qué insumos y operaciones​
( [fuente](TUTORIALSPOINT.COM) )
. Los ERP orientados a manufactura (SAP, Oracle, etc.) poseen módulos de planificación y control de producción (por ej. SAP PP) que permiten gestionar todo el ciclo de vida de estas órdenes, desde su creación hasta su cierre, integrando necesidades de materiales, capacidad y costos. El ciclo típico incluye las siguientes etapas:
1. **Planificación y creación de la orden** – El proceso productivo arranca a partir de una demanda: pedidos de venta confirmados, pronósticos o niveles de stock objetivo. El MRP (Material Requirements Planning) del ERP analiza esa demanda junto con el inventario disponible y órdenes en curso, y genera órdenes planificadas para producir los ítems necesarios. Un planificador de producción revisa esas propuestas y convierte las relevantes en órdenes de producción firmes​
( [fuente](TUTORIALSPOINT.COM) )
. Alternativamente, la orden puede crearse manualmente (por ejemplo, para una orden urgente o prototipo). Al crear la orden, el ERP carga automáticamente la lista de materiales (BOM) y la hoja de ruta (routing) del producto, es decir, los componentes requeridos y las operaciones de fabricación necesarias, con sus tiempos estándar​
( [fuente](TUTORIALSPOINT.COM) )
. Se asigna un número de orden y se define la cantidad y fecha de finalización esperada. Actores: planificador de producción.
2. **Programación y liberación de la orden** – Antes de ejecutarse, la orden puede pasar por una etapa de planificación detallada de recursos y liberación. La programación fina consiste en asignar la orden a una fecha/hora específica y a ciertos centros de trabajo o máquinas, optimizando la secuencia (esto se apoya en herramientas de scheduling del ERP teniendo en cuenta la capacidad disponible y otros trabajos en curso​
( [fuente](MRPEASY.COM) )
). Luego, la orden de producción se libera para su ejecución: esto es un estatus que autoriza al taller a comenzar a trabajar y permite registrar consumos y avances en el sistema​
( [fuente](COMMUNITY.SAP.COM) )
. En SAP, por ejemplo, una orden “creada” no puede imputar materiales hasta que se “libera” (CO02/CO05). Actores: planificador o jefe de producción (libera la orden); supervisores de planta.
3. **Aprovisionamiento de materiales (Emisión)** – Con la orden liberada, se aseguran todos los materiales necesarios. El ERP habrá reservado (o «asignado») del inventario los componentes requeridos según la BOM. El personal de almacén procede a la emisión de materiales a la orden, registrando en el sistema la salida de las materias primas hacia la producción (goods issue a la orden)​
( [fuente](COMMUNITY.SAP.COM) )
. Al hacer esto, el inventario se reduce automáticamente y los costos de esos insumos se asignan a la orden de producción (quedando en curso en cuentas de trabajo en proceso). En algunos casos se usa backflushing (descontar automáticamente los consumos estándar al confirmar la producción). Actores: almacén/magazzino (entrega materiales).
4. **Ejecución y control en planta** – Esta es la fase donde ocurre la fabricación física. Los operarios realizan las operaciones secuenciales definidas (mezclado de ingredientes, envasado, etiquetado, etc., en el caso de cosméticos). A medida que avanzan, se llevan registros en el ERP: por cada operación se puede hacer una confirmación indicando la cantidad producida en esa etapa, el tiempo empleado, y si hubo desperdicios o rechazos. Las confirmaciones pueden ser totales al final o parciales por fase, según la granularidad deseada​
( [fuente](COMMUNITY.SAP.COM) )
​
( [fuente](TUTORIALSPOINT.COM) )
. También en esta etapa se realizan controles de calidad en proceso: por ejemplo, tras mezclar un lote de champú, se toma una muestra para verificar pH, viscosidad u otros parámetros. El sistema puede estar configurado para requerir inspecciones de calidad en ciertos puntos (integración con módulo QM), generando lotes de inspección que el personal de calidad debe evaluar antes de continuar​
( [fuente](MRPEASY.COM) )
. Actores: operarios de producción; supervisores; personal de calidad (si aplica).
5. **Finalización: recepción de producto terminado y cierre** – Una vez completadas todas las operaciones y verificado que el producto cumple las especificaciones, la orden de producción se cierra. Antes, se registra la Recepción de mercancía de los productos terminados: el inventario de producto terminado en almacén aumenta en la cantidad fabricada, ligada a la orden (en SAP, movimiento 101 contra orden de producción, equivalente a goods receipt)​
( [fuente](MRPEASY.COM) )
. Si el producto terminado requiere inspección final de calidad, el ERP lo ingresará inicialmente en stock de calidad (Quality Inspection) hasta su liberación. Al contabilizar la recepción, el sistema calcula costos: reúne los costos reales de materiales consumidos y tiempos imputados, comparándolos con lo planificado; luego se realiza la liquidación de la orden, asignando cualquier variancia de costo a las cuentas correspondientes (por ejemplo, diferencias a resultados o a ajuste de inventario). Finalmente la orden se marca como cerrada (estatus Closed/Technically Complete), impidiendo más movimientos. Actores: almacén de producto terminado; controller o contabilidad de costos (revisa costos); calidad (libera producto si estaba en inspección).
Todo este ciclo “sigue una secuencia clara de acontecimientos, cada uno basado en el anterior: comienza con la creación del pedido... planificación de materias primas... programación... ejecución con controles de calidad... y se completa cuando el producto terminado cumple especificaciones y está listo para entrega o almacén”​
( [fuente](MRPEASY.COM) )
​
( [fuente](MRPEASY.COM) )
. Un ERP integra estas fases de manera que producción, almacén, calidad y costos trabajen sobre la misma orden. Por ejemplo, en SAP la orden de fabricación contiene pestañas con la lista de componentes (con sus movimientos de salida), las operaciones (con tiempos confirmados), lotes de inspección QM asociados, y la contabilización de entrada de los productos terminados. La trazabilidad es total: se puede consultar qué lotes de materia prima fueron usados (importante para cosméticos, por requisitos sanitarios y de trazabilidad), gracias a la gestión de lotes/series integrada​
( [fuente](MRPEASY.COM) )
. Además, el ERP permite analizar la eficiencia: comparando cantidades plan vs reales, detectando si hubo desvíos o problemas (por ejemplo, consumo excesivo de un ingrediente) para tomar acciones de mejora.

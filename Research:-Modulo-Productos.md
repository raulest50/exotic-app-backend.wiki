En la mayoría de los ERPs y sistemas MRP (p. ej., SAP, Oracle), se suele manejar un solo concepto principal llamado “Material” (o “Item”). A ese “Material” se le asigna un tipo que determina si es materia prima, material de empaque, semiterminado, terminado, etc. Luego, las listas de materiales (BOM) o “recetas” se componen de dichos materiales como componentes o insumos. A continuación, te dejo un resumen de cómo se suele usar el vocabulario más “estándar” en estas aplicaciones:

# 1. Material o Ítem
* **Definición general**
En SAP u Oracle, por ejemplo, se define un “Material” (también llamado “Ítem” en otros sistemas). Todos los artículos—desde químicos, empaques, repuestos, productos semiterminados o terminados—se contemplan como “Material”, solo que cada uno pertenece a un tipo de material distinto.

* **Tipos de Material más comunes**

1. **Materia Prima** (en SAP suele llamarse ROH por Raw Material): Son insumos que entran directamente en la elaboración o formulación del producto, normalmente químicos o ingredientes de la formulación.

2. **Material de Empaque** (a veces VERP en SAP, de Verpackung): Botellas, cajas, etiquetas, envoltorios, etc.

3. **Semiterminado** (en SAP es HALB, de Halbfabrikat): Producto que ya se ha elaborado parcialmente y requiere de procesos adicionales para convertirse en un producto terminado.

4. **Terminado** (en SAP es FERT, de Fertigerzeugnis): Producto final listo para la venta.

Dependiendo del ERP, puede haber variaciones o subtipos adicionales (por ejemplo, “servicios” en caso de facturación de horas, “suministros de oficina”, etc.), pero los 4 listados arriba suelen ser los más usados en una manufactura estándar.


# 2. Materia Prima vs. Material de Empaque
En muchas empresas, **materia prima** se entiende como lo estrictamente necesario para elaborar la “fórmula” o “receta química” del producto (en tu caso, los químicos capilares).
Los **materiales de empaque** se suelen manejar como otra categoría separada, aunque a nivel de inventario también son “materiales” que se consumen en la producción para crear el producto terminado. De hecho, dentro de un sistema MRP, ambos contribuyen al cálculo de necesidades (se compran y se planifican), pero la distinción se hace en parte para:

Aplicar reglas de inventario distintas (ej. existencias de químicos se almacenan con requerimientos de seguridad, los empaques no).

Facilitar la contabilidad de costos, pues la materia prima suele ir al costo de producción directo y los empaques a veces tienen otro manejo contable.

Por lo tanto, **no es incorrecto** llamar a los materiales de empaque también “materia prima” en un sentido muy amplio de “cualquier cosa que entra a la producción”. Sin embargo, en la práctica se los separa en un “tipo de material” diferente, porque su naturaleza y su gestión son distintas.

# 3. Insumos (o Componentes)
En muchas aplicaciones se les llama “Componentes de la Lista de Materiales **(BOM)**” o simplemente “componentes” de producción.
La palabra insumo en Latinoamérica se usa como sinónimo de “todo aquello que se consume para la producción”. Entonces, químicamente o conceptualmente, “insumos” puede englobar tanto materia prima como empaques o cualquier otro recurso consumible.

En SAP, por ejemplo, al dar de alta un BOM (lista de materiales) para un producto semiterminado o terminado, cada renglón de la BOM se denomina “Componente”.

Es válido referirse a ellos en tu aplicación como “insumos” si prefieres un término genérico. Solamente asegúrate de que tenga correspondencia clara con el concepto de “componentes” o “partes” en otras aplicaciones ERP.


# 4. Recomendación de Modelado
Lo más “estándar” es que en tu sistema:

Definas una **clase** (o entidad) genérica: Material o Item.

Esa clase tenga un campo o enumeración tipoDeMaterial que pueda ser:

MateriaPrima

MaterialEmpaque

Semiterminado

Terminado

(y si quieres, más subtipos en el futuro)

Para la **producción** de un semiterminado o terminado, definas un **Bill of Materials (BOM)** o alguna tabla que relacione:

El “material padre” (ej. el semiterminado X que estoy fabricando).

Sus “componentes” (cada línea apunta a un Material con cierta cantidad requerida).

El término “Insumos” puedes usarlo como sinónimo de “componentes del BOM” en tu aplicación (en SAP se usa “Componentes”, en algunos ERPs en español verás “Insumos” o “Partes”).

De esa manera, tu vocabulario estará alineado con lo que se suele encontrar en sistemas ERP grandes:

**Materia prima (ROH)**: Químicos / ingredientes base.

**Material de empaque (VERP)**: Botellas, etiquetas, tapas, etc.

**Semiterminado (HALB)**: Producto en proceso, todavía no apto para la venta.

**Terminado (FERT)**: Producto final, apto para venta/distribución.

**Componentes o insumos (en un BOM)**: Todas las entradas necesarias para fabricar algo.

Observaciones finales
No hay una sola manera “absoluta” de llamarlo en todos los sistemas, pero la distinción entre ROH (raw material), VERP (packaging), HALB (semi-finished) y FERT (finished) es casi universal en SAP y muy común en Oracle, Microsoft Dynamics, etc.

“Insumo” se usa mucho en Latinoamérica como genérico (equivalente a “component”), y está bien que lo uses, solo que internamente sí conviene que tengas el atributo que distinga si ese insumo es materia prima o empaque, por ejemplo, para fines de contabilidad y planeación de compras.

---

**ROH**: Rohstoffe - Significa “materias primas” (raw materials).

**VERP**: Verpackung - Significa “material de empaque” (packaging materials).

**HALB**: Halbfabrikat - Significa “producto semiterminado” (semi-finished product).

**FERT**: Fertigerzeugnis - Significa “producto terminado” (finished product).

**BOM**: Bill of Materials - Es la “lista de materiales” o receta que define qué componentes se necesitan para fabricar un producto.
# ERP para una empresa manufacturera mediana: SAP, Oracle y otros
Las pymes industriales cuentan hoy con varias soluciones ERP consolidadas en el mercado que cubren todas las funciones de manufactura, inventarios, ventas y finanzas. SAP y Oracle son dos referentes: SAP ofrece sistemas tanto para grandes corporaciones como para medianas empresas (por ejemplo, SAP S/4HANA para entornos corporativos y SAP Business One enfocado a pymes), mientras que Oracle cuenta con soluciones como Oracle ERP Cloud y la popular plataforma Oracle NetSuite orientada a empresas medianas. De hecho, SAP Business One y Oracle NetSuite son considerados dos de las soluciones ERP “estrella” para pequeñas y medianas empresas, ambas con funcionalidades amplias que las convierten en opciones líderes para este segmento​
  ( [fuente](BLOG.CONSENSUSINTL.COM) )
. Junto a estos, destacan también Microsoft Dynamics 365 (en sus ediciones Business Central para pymes o Finance & Operations para compañías mayores) y plataformas emergentes u open-source como Odoo, que han ganado terreno por su modularidad y costos accesibles. Cada sistema presenta fortalezas a considerar según el contexto de la empresa. SAP Business One, por ejemplo, brinda un conjunto muy completo de módulos (contabilidad, CRM, compras, gestión de inventarios, planificación de producción, control de calidad, etc.) en una solución única​
MRPEASY.COM
. Es altamente personalizable e incluso puede desplegarse localmente o en la nube, ofreciendo flexibilidad en la implementación​
  ( [fuente](BLOG.CONSENSUSINTL.COM) )
. Oracle NetSuite, por su parte, es 100% nube y destaca por su escalabilidad y amplio ecosistema, integrando de forma nativa funcionalidades de múltiples áreas de negocio bajo un modelo SaaS. Microsoft Dynamics 365 ofrece integración natural con herramientas de Office 365 y un entorno familiar, con módulos robustos para manufactura e inventarios. Odoo, en el ámbito de las pymes, brinda un modelo modular donde se pueden habilitar gradualmente funciones (compras, almacén, fabricación, ventas, etc.) con la ventaja de código abierto, aunque puede requerir mayor esfuerzo de personalización. En el contexto descrito (empresa mediana de manufactura en crecimiento), un ERP escalable y adaptable es crucial. Soluciones como SAP Business One u Oracle NetSuite podrían ajustarse bien, al igual que Dynamics 365 Business Central, permitiendo iniciar con los módulos esenciales e incorporar mayor funcionalidad conforme la empresa expanda operaciones. Lo importante es que el ERP elegido soporte todos los procesos integrados que veremos a continuación – compras, producción, ventas, inventarios, calidad – de manera cohesiva. A continuación, se detalla cada ciclo de vida de estos procesos clave, sus etapas, actores involucrados y la forma en que los ERP facilitan su gestión integral.


# Ciclo de vida de una Orden de Compra (Procure-to-Pay)

El ciclo de vida de una orden de compra abarca todo el proceso de adquisición, desde la detección de una necesidad de insumo hasta el pago al proveedor. En términos generales (también llamado proceso Procure-to-Pay), “inicia con la generación de una solicitud de compra y continúa hasta el pago final por los bienes o servicios”, involucrando controles de calidad y cumplimiento en cada paso​
. En sistemas ERP como SAP u Oracle, este ciclo se gestiona de manera integrada mediante el módulo de compras (en SAP, el módulo MM - Materials Management). A continuación se describen sus etapas típicas y cómo se gestionan:


1. **Determinación de necesidades (Solicitud de compra)** – El proceso inicia cuando un área de la empresa identifica la necesidad de un material o servicio. Esto puede ocurrir de forma manual (por ejemplo, un encargado de producción detecta falta de cierto insumo) o automática (mediante una corrida MRP que sugiere aprovisionar materiales para cumplir un plan de producción). Se crea entonces una solicitud de pedido (purchase requisition) que detalla el material requerido, cantidad y fecha estimada​
( [fuente](DEUSTOFORMACION.COM) )
. Este documento interno es la petición formal al departamento de compras para que inicie el aprovisionamiento. En ERP, la solicitud de compra queda registrada con un número único, y puede configurarse un flujo de aprobaciones según montos o políticas (ej. aprobación por un gerente antes de proceder). Actores: área solicitante (producción, mantenimiento u otra) y aprobadores internos.
2. **Petición de ofertas y selección de proveedor (Cotización)** – Con la requisición aprobada, el comprador evalúa proveedores. En muchos casos, especialmente para insumos importantes o nuevos proveedores, se emite una solicitud de cotización (RFQ) a varios posibles proveedores​
( [fuente](DEUSTOFORMACION.COM) )
. Los proveedores envían sus ofertas (precios, plazos, condiciones) y el sistema ERP permite registrar esas cotizaciones. Luego, se realiza la selección del proveedor más adecuado, comparando precios y condiciones. SAP, por ejemplo, cuenta con transacciones para comparar ofertas y asignar la mejor opción automáticamente​
( [fuente](DEUSTOFORMACION.COM) )
. Actores: comprador o departamento de adquisiciones; proveedores externos.
3. **Emisión de la Orden de Compra (PO)** – Tras elegir proveedor, se genera la Orden de Compra propiamente dicha. La orden de compra es un documento formal y contractual donde la empresa compra X cantidad de un material al proveedor seleccionado, bajo ciertas condiciones de precio y entrega​
( [fuente](DEUSTOFORMACION.COM) )
. En este punto, el ERP consolida la información: datos del proveedor, ítems a comprar, cantidades, precios acordados, fecha esperada de entrega, términos logísticos (incoterms, transporte) y de pago. En SAP, la creación del PO enlaza con la cotización seleccionada (arrastrando los datos) y asigna un número de orden (transacción ME21N)​
( [fuente](DEUSTOFORMACION.COM) )
. Puede requerir también aprobación según políticas (estrategias de liberación). Actores: comprador (crea la OC) y manager (si aprueba); proveedor (recibe la orden).
4. **Seguimiento y entrega de mercancías** – Una vez enviada la orden al proveedor, se hace el seguimiento hasta la entrega. Cuando el proveedor envía la mercancía, el área de almacén de la empresa realiza la Recepción de mercancías. En el ERP se registra una entrada de mercancía contra la orden de compra – en SAP mediante transacción MIGO​
( [fuente](DEUSTOFORMACION.COM) )
. Este paso es crítico: al hacer posting de la entrada, el sistema aumenta el inventario del material en el almacén correspondiente y enlaza esa recepción a la orden de compra. En muchos ERP, el stock recibido queda marcado “pendiente de inspección de calidad” si el material lo requiere (más adelante se detalla calidad). Actores: proveedores (envían bienes) y personal de almacén (recibe, verifica cantidades y calidad inicial).
5. **Verificación de factura y pago** – El proveedor envía la factura de los bienes suministrados. El departamento de cuentas por pagar efectúa entonces la verificación de la factura en el ERP, es decir, ingresa la factura en el sistema (en SAP con transacción MIRO)​
( [fuente](DEUSTOFORMACION.COM) )
. El sistema realiza automáticamente la conciliación de la factura con la orden de compra y la recepción: valida que los precios facturados coinciden con la OC y que las cantidades facturadas no exceden lo recibido​
( [fuente](DEUSTOFORMACION.COM) )
. Este matching de 3 vías (OC – Recepción – Factura) asegura control y evita pagos incorrectos. Si todo concuerda, el documento de factura queda contabilizado, generando una obligación de pago al proveedor en el módulo financiero. Finalmente, se realiza el pago al proveedor (vía módulo de pagos/tesorería del ERP, por ejemplo con propuesta de pago automática). En SAP FI, el pago liquida la obligación registrada​
( [fuente](DEUSTOFORMACION.COM) )
. Con el pago, el ciclo de compras se completa. Actores: cuentas por pagar / finanzas (registran factura y ejecutan pago); proveedor (recibe el pago).

![image](https://github.com/user-attachments/assets/a59408bb-b78b-4b18-b7bf-51cd9a36f53a)

Figura 1: Flujo típico del ciclo de aprovisionamiento (Procure-to-Pay) en SAP. Inicia con la solicitud de pedido y finaliza con el pago al proveedor, pasando por la orden de compra, recepción de mercancía y verificación de factura​


En todo este proceso, un ERP robusto aporta integración y trazabilidad total. Cada documento (requisición, OC, entrada, factura) está enlazado en el sistema, permitiendo seguir la pista de una compra de principio a fin​
( [fuente](DEUSTOFORMACION.COM) )
​
( [fuente](DEUSTOFORMACION.COM) )
. Por ejemplo, desde la orden de compra se puede visualizar qué mercancía se recibió y qué facturas están registradas, facilitando auditoría. Además, la información fluye entre módulos: la recepción de mercancía actualiza automáticamente el inventario y genera asientos contables de valorización, mientras que la verificación de factura impacta las cuentas por pagar y la contabilidad. Un ERP también aplica controles: no se podrá pagar una factura sin OC o sin recepción (según configuración), garantizando cumplimiento de procedimientos. Todo esto es especialmente valioso para una pyme en expansión, pues asegura “tener control de las existencias – cuándo llegan, dónde se colocan… – y contar con documentos justificativos para procesar las facturas a pagar”​ , reduciendo errores y costos. ( [fuente](COMPUTERWEEKLY.COM) ) ( [fuente](ORACLE.COM) )


---


En los ERP de alta reputación como **SAP**, **Oracle ERP Cloud**, **Microsoft Dynamics 365**, y otros similares, la forma de pago como *crédito, contado o mixta* se maneja comúnmente de la siguiente forma a nivel de modelado de datos (entidades/tablas):

---

### 📌 **Ubicación del atributo “forma de pago” (condición de pago)**

#### 1. **Tabla o entidad del proveedor**
- Aquí se define la **condición de pago por defecto** que se aplicará a las órdenes de compra generadas para ese proveedor.
- En SAP, por ejemplo, se usa la tabla **LFM1** (datos de compras del proveedor) y el campo es `ZTERM` (Condición de pago).
- En Oracle, este dato suele estar en una tabla relacionada con *AP Suppliers* o *Supplier Sites*.

> ⚠️ Esta condición puede ser sobreescrita al momento de crear una orden de compra específica.

#### 2. **Tabla o entidad de la orden de compra**
- La orden de compra concreta guarda su **propia condición de pago**, ya que puede ser diferente a la del proveedor por defecto.
- En SAP, está en la tabla **EKKO** (cabecera de orden de compra), también en el campo `ZTERM`.
- En Oracle E-Business Suite, se encuentra en la tabla `PO_HEADERS_ALL` bajo el campo `PAYMENT_TERMS_ID`.

#### 3. **Catálogo maestro de condiciones de pago**
- Es común que exista una tabla de referencia que contiene todas las posibles condiciones de pago, con su descripción y parámetros asociados (días de crédito, anticipos, etc.)
- Ejemplos:
  - SAP: Tabla **T052**
  - Oracle: Tabla `AP_TERMS_TL` y `AP_TERMS`

---

### 🧠 Buenas prácticas en estos ERPs
- Se **define por defecto en el proveedor**, pero se guarda explícitamente en cada orden para permitir modificaciones.
- Esto **garantiza trazabilidad** y permite analizar cambios en condiciones de pago a lo largo del tiempo.
- En sistemas modernos también puede vincularse a acuerdos marco o contratos globales.

---

para incluir **condiciones de pago mixtas**, como por ejemplo:  
> “50% anticipado y 50% a 30 días”.

Esto es común en ERPs robustos como SAP u Oracle, donde la condición de pago puede estar compuesta por **múltiples líneas**, cada una con un **porcentaje**, **tipo de vencimiento**, y **número de días**.

---

## 🧩 Modelo en Java + JPA con condiciones mixtas

### 1. 📄 Entidad `CondicionPago` (cabecera)

```java
@Entity
@Table(name = "condicion_pago")
public class CondicionPago {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String codigo;       // ej: MIX50-30D
    private String descripcion;  // ej: 50% anticipado, 50% a 30 días

    @OneToMany(mappedBy = "condicionPago", cascade = CascadeType.ALL)
    private List<DetallePago> detalles;
}
```

---

### 2. 📄 Entidad `DetallePago` (detalle de porcentaje y días)

```java
@Entity
@Table(name = "detalle_pago")
public class DetallePago {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Integer porcentaje; // ej: 50
    private Integer dias;       // ej: 0 para anticipado, 30 para a 30 días

    @ManyToOne
    @JoinColumn(name = "condicion_pago_id")
    private CondicionPago condicionPago;
}
```

---

### 3. 📄 Proveedor y OrdenCompra quedan igual:

Ambas se siguen asociando a una `CondicionPago`.

---

## 🧱 Modelo SQL Normalizado

```sql
CREATE TABLE condicion_pago (
    id BIGINT PRIMARY KEY,
    codigo VARCHAR(10) UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE detalle_pago (
    id BIGINT PRIMARY KEY,
    porcentaje INT NOT NULL CHECK (porcentaje BETWEEN 1 AND 100),
    dias INT NOT NULL,
    condicion_pago_id BIGINT,
    FOREIGN KEY (condicion_pago_id) REFERENCES condicion_pago(id)
);

CREATE TABLE proveedor (
    id BIGINT PRIMARY KEY,
    nombre VARCHAR(255),
    condicion_pago_id BIGINT,
    FOREIGN KEY (condicion_pago_id) REFERENCES condicion_pago(id)
);

CREATE TABLE orden_compra (
    id BIGINT PRIMARY KEY,
    proveedor_id BIGINT,
    condicion_pago_id BIGINT,
    FOREIGN KEY (proveedor_id) REFERENCES proveedor(id),
    FOREIGN KEY (condicion_pago_id) REFERENCES condicion_pago(id)
);
```

---

### ✅ Ventajas de este enfoque
- Permite modelar **términos de pago complejos**.
- Escalable a cualquier número de tramos (anticipos, cuotas a plazos, etc.).
- Puede usarse también para **ventas**, no solo compras.



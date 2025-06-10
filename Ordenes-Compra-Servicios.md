# Research: Órdenes de Compra de Servicios vs. Materiales y Activos

## 1. Introducción
En los ERPs modernos (SAP S/4HANA, Oracle Cloud ERP, Dynamics 365, NetSuite, Infor, Epicor, etc.) se distinguen tres grandes tipos de adquisición desde el módulo de compras:
1. **Materiales de inventario** (stock)  
2. **Activos fijos** (capitalizables)  
3. **Servicios** (gastos operativos)  

Aunque todos comparten un flujo P2P (Purchase-to-Pay), su tratamiento interno, contable y de recepción es distinto. Esta página explora:
- Las diferencias clave entre servicios y materiales/activos.
- Dos posibles diseños de entidad en tu backend: unificado o separado.
- Recomendaciones y ciclo de vida de la orden de compra de servicios.

---

## 2. Diferencias clave

### 2.1 Inventario vs. servicio  
- **Materiales**: generan entrada de mercancías, incrementan stock y afectan cuentas de inventario.  
- **Servicios**: no tienen stock físico; su recepción se registra como “hoja de entrada de servicios” y afecta directamente a cuentas de gasto o centros de costo.

### 2.2 Imputación contable  
- **Materiales**: imputación a inventario (activo circulante → costo de ventas).  
- **Activos fijos**: imputación a activo fijo (FI-AA), generan registro maestro de activo.  
- **Servicios**: imputación a gasto (centro de costo / cuenta de gasto) al confirmar la prestación.

### 2.3 Unidad de medida y recepción  
- **Materiales**: unidades físicas (kg, uds …) → goods receipt (MM).  
- **Servicios**: horas, hitos o montos fijos → sheet of services (ML81N en SAP) → requiere aprobación antes de asiento contable.

---

## 3. Diseño de entidades en el backend

### 3.1 Modelo unificado  
- **Una sola entidad** `OrdenCompra` con líneas diferenciadas por:
  - Tipo de línea / categoría (stock, servicio, activo).
  - Imputación contable (centro de costo, activo, almacén).
- **Ventajas**: menos tablas, posibilidad de mezclar líneas de distinto tipo en una misma orden.  
- **Desventajas**: lógica más compleja (flujos de recepción, validaciones y UI condicionales según tipo).

### 3.2 Modelo separado  
- **Entidades distintas** por tipo de compra:
  - `OrdenCompraMateriales`
  - `OrdenCompraActivo`
  - **`OrdenCompraServicio`** ← propuesta
- **Ventajas**: claridad en código y UI; reglas de negocio independientes; formularios ajustados a cada tipo.  
- **Desventajas**: duplicación de campos comunes; reportes unificados requieren consolidación.

---

## 4. Recomendación
Dado que ya manejas `OrdenCompraMateriales` y `OrdenCompraActivo`, **crea también** una entidad **`OrdenCompraServicio`** con:
- Cabecera: proveedor, fechas, totales, condiciones de pago, estado, centro de costo.  
- Detalle: lista de `ItemOrdenServicio` (descripción, cantidad de horas/unidades, precio unitario).  
- Campos de imputación contable (cuenta de gasto o centro de costo).
- Flujo de aprobación y estados propios (borrador → pendiente aprobación → aprobado → emitido → cerrado).

---

## 5. Ciclo de vida de la OC de servicio y flujo de aprobación

1. **Solicitud interna**  
   - Área solicitante crea borrador en `OrdenCompraServicio`.
2. **Aprobación**  
   - Rol “Aprobador” revisa y cambia estado (pendiente → aprobado / rechazado).
3. **Emisión al proveedor**  
   - Estado “Emitida”; se notifica al proveedor.
4. **Ejecución y aceptación**  
   - Se registra una **Recepción de Servicio** (o se marca línea como recibida) por parte del responsable.
5. **Verificación de factura**  
   - Se enlaza `FacturaCompraServicio` con la OC y la recepción; validación “3 vías” (OC – servicio – factura).
6. **Pago y cierre**  
   - Tras registro y aprobación de factura → estado “Cerrada/Pagada”.

---

## 6. Conclusión
- **Servicios no generan stock**, su recepción y contabilización siguen un flujo distinto.  
- **Modelo separado** favorece claridad y cumplimiento de buenas prácticas contables.  
- Implementa **`OrdenCompraServicio`** con su propio detalle y flujo de aprobación/recepción.

---

## 7. Referencias
- SAP: Hoja de entrada de servicios (ML81N) y tipos de imputación (K, A, etc.).  
- Dinamics 365: Productos de tipo “Servicio” sin impacto de inventario.  
- Prácticas P2P: control de 3 vías (OC – recepción – factura) y liberación de órdenes.

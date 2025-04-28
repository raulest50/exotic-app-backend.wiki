## Tutorial paso a paso: contabilidad por partida doble

A continuación tienes un **tutorial paso a paso**, sin código, que muestra **cuándo** y **cómo** se generan los asientos contables (header + líneas) y cómo se ven afectadas las cuentas en cada fase de:

1. **Compra de materiales** (orden–recepción–pago)  
2. **Producción de shampoo** (emisión–desperdicio–recepción–desperdicio final)  

---

## Resumen rápido

- **Compras**: No se contabiliza al crear la OC, sino al **recibir** (“ingreso a almacén”) y al **pagar** la factura.  
- **Producción**:  
  - Materiales → **WIP** al emitir  
  - Gasto de **scrap** al ocurrir el desperdicio  
  - Producto terminado → **Inventario FG** al recibir  
  - Gasto de **scrap FG** al desperdiciar unidades terminadas  
- Cada evento crea **un solo asiento** con dos o más líneas (`debit`/`credit`) que siempre cuadran.

---

# 1. Escenario: Compra de 3 materiales al mismo proveedor

| Material | Cantidad | Precio Unitario | Subtotal |
|----------|---------:|----------------:|---------:|
| A        |       10 |            \$5  |     \$50 |
| B        |       20 |            \$8  |    \$160 |
| C        |       15 |           \$10  |    \$150 |
| **Total**|          |                 | **\$360** |

### 1.1. Recepción en almacén

**Cuándo**: Cuando el almacén registra el ingreso físico de la mercancía.  
**Asiento contable generado**:  
- **Dr.** Inventario de Materiales \$360  
- **Cr.** Cuentas por Pagar \$360 ([Ramp](https://ramp.com/blog/accounts-payable-journal-entry?utm_source=chatgpt.com))  

> _“Cuando se registra una factura de proveedor, Cuentas por Pagar se acredita y la cuenta de inventario (u otro gasto) se debita”_ ([AccountingCoach](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com))

### 1.2. Pago al proveedor

**Cuándo**: Al emitir el pago (transferencia/ticket).  
**Asiento contable generado**:  
- **Dr.** Cuentas por Pagar \$360  
- **Cr.** Banco/Efectivo \$360 ([AccountingCoach](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com))  

> _“Cuando se paga una factura, Cuentas por Pagar se debita y la cuenta de efectivo se acredita”_ ([Investopedia](https://www.investopedia.com/terms/a/accountspayable.asp?utm_source=chatgpt.com))

---

# 2. Escenario: Producción de shampoo con 4 materiales

| Componente | Cantidad requerida | Costo Unitario | Subtotal |
|------------|------------------:|---------------:|---------:|
| M1         |               100 |            \$1 |     \$100 |
| M2         |                50 |            \$2 |     \$100 |
| M3         |               200 |          \$0.50|     \$100 |
| M4         |                10 |            \$5 |      \$50 |
| **Total**  |                   |                | **\$350** |

Además:  
- Se desperdician **2 unidades de M2** (\$2×2=\$4) durante la emisión y se emiten **2 adicionales** (\$4 más).  
- Al final, de las **n unidades** de FG se desperdicia **1 unidad** (costo estimado \$3.54).

### 2.1. Emisión de materias primas a producción

**Cuándo**: Al dispensar materiales al área de producción.  
**Asiento contable generado**:  
- **Dr.** WIP (Work-in-Process) \$350  
- **Cr.** Inventario de Materias Primas \$350 ([Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))  

> _“Para reclasificar materias primas a WIP, se debita WIP y se acredita Inventario de materias primas”_ ([Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))

### 2.2. Desperdicio en emisión

**Cuándo**: Inmediatamente al detectar la falla de 2 u. de M2.  
**Asiento contable generado**:  
- **Dr.** Gasto de Scrap de Materiales \$4  
- **Cr.** Inventario de Materias Primas \$4 ([Wall Street Prep](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com))  

> _“El ajuste por inventario deteriorado o scrap se debita a gasto y acredita inventario”_ ([Wall Street Prep](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com))

### 2.3. Emisión adicional de materiales

**Cuándo**: Al reemitir las 2 unidades faltantes.  
**Asiento contable generado**:  
- **Dr.** WIP \$4  
- **Cr.** Inventario de Materias Primas \$4 ([Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))  

> _“Cada emisión real de material a producción crea el asiento WIP vs. Inventario”_ ([Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))

### 2.4. Recepción de producto terminado

**Cuándo**: Al completar y verificar n unidades de shampoo aptas para almacén.  
**Asiento contable generado**:  
- **Dr.** Inventario de Productos Terminados \$350  
- **Cr.** WIP \$350 ([Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))  

> _“Al finalizar producción, se reclasifica WIP a Inventario de FG”_ ([Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))

### 2.5. Desperdicio de producto terminado

**Cuándo**: Al detectar la 1 u. de shampoo defectuosa en inspección final.  
**Asiento contable generado**:  
- **Dr.** Gasto de Scrap de FG \$3.54  
- **Cr.** Inventario de Productos Terminados \$3.54 ([Viindoo](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com))  

> _“En manufactura, el scrap de FG se registra debitando la cuenta de gastos de scrap y acreditando Inventario FG”_ ([Viindoo](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com))

---

## ¿Por qué en estos momentos y no antes?

1. **Orden de Compra** es sólo un compromiso, no un evento financiero hasta su **recepción** ([BILL](https://www.bill.com/learning/accounts-payable-journal-entry?utm_source=chatgpt.com)).  
2. La **contabilización** ocurre cuando cambia un activo (inventario) o una obligación (CXP), o cuando se incurre en un gasto (scrap).  
3. Cada asiento es **inmutable**: no se adelanta ni retrasa; sigue el flujo físico y legal de bienes y pagos.

---

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>Plan de cuentas mínimo para compras y producción</h3>

Código | Nombre | Tipo de Cuenta | Saldo Normal | Uso clave
-- | -- | -- | -- | --
1000 | Caja | Activo | Débito | Registro de pagos en efectivo (si lo usas)
1010 | Banco | Activo | Débito | Cuenta bancaria para pagos
1200 | Inventario Materias Primas | Activo | Débito | Stock de MP antes de producción
1210 | Inventario WIP (Trabajo en Proceso) | Activo | Débito | Costos de MP ya emitida a producción
1220 | Inventario Productos Terminados (FG) | Activo | Débito | Stock de producto terminado
2000 | Cuentas por Pagar – Proveedores | Pasivo | Crédito | Obligaciones con proveedores al recibir factura
5200 | Gasto por Scrap (Desperdicio) | Gasto | Débito | Pérdidas por material o producto defectuoso


<hr>
<h3>Operaciones contables</h3>
<ol>
<li>
<p><strong>Recepción de compras</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">1200 Inventario Materias Primas</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">2000 Cuentas por Pagar – Proveedores</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Pago a proveedor</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">2000 Cuentas por Pagar – Proveedores</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">1000 Caja</code> o <code inline="">1010 Banco</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Consumo en producción</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">1210 Inventario WIP (Trabajo en Proceso)</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">1200 Inventario Materias Primas</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Scrap de materias primas</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">5200 Gasto por Scrap (Desperdicio)</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">1200 Inventario Materias Primas</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Recepción de producto terminado</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">1220 Inventario Productos Terminados (FG)</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">1210 Inventario WIP (Trabajo en Proceso)</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Scrap de producto terminado</strong></p>
<ul>
<li>
<p><strong>Débito</strong>: <code inline="">5200 Gasto por Scrap (Desperdicio)</code></p>
</li>
<li>
<p><strong>Crédito</strong>: <code inline="">1220 Inventario Productos Terminados (FG)</code></p>
</li>
</ul>
</li>
</ol>
<p>Con este esquema en Markdown tendrás claras las cuentas iniciales y las asientos que debes generar en cada paso del ciclo de compras y producción.</p></body></html><!--EndFragment-->
</body>
</html>



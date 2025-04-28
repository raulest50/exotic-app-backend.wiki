<html>
<body>
<h2>1. Escenario: Compra de 3 materiales al mismo proveedor</h2>

Material | Cantidad | Precio Unitario | Subtotal
-- | -- | -- | --
A | 10 | $5 | $50
B | 20 | $8 | $160
C | 15 | $10 | $150
Total |   |   | $360


<p>Además:</p>
<ul>
<li>
<p>Durante emisión al piso, se desperdician <strong>2 unidades de M2</strong> ($2×2=$4) y se emiten <strong>2 adicionales</strong> ($4 más).</p>
</li>
<li>
<p>Al final, de las <strong>n unidades</strong> de FG se desperdicia <strong>1 unidad</strong> (costo estimado $3.54).</p>
</li>
</ul>
<h3>2.1. Emisión de materias primas a producción</h3>
<p><strong>Cuándo</strong>: Al dispensar materiales al área de producción.</p>
<p><strong>Asiento contable generado</strong>:</p>
<ul>
<li>
<p><strong>Dr.</strong> WIP (Work-in-Process) $350</p>
</li>
<li>
<p><strong>Cr.</strong> Inventario de Materias Primas $350  (<a href="https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com">Universal CPA Review</a>)</p>
</li>
</ul>
<blockquote>
<p><em>“Para reclasificar materias primas a WIP, se debita WIP y se acredita Inventario de materias primas”</em> (<a href="https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com">Universal CPA Review</a>)</p>
</blockquote>
<h3>2.2. Desperdicio en emisión</h3>
<p><strong>Cuándo</strong>: Inmediatamente al detectar la falla de 2 u. de M2.</p>
<p><strong>Asiento contable generado</strong>:</p>
<ul>
<li>
<p><strong>Dr.</strong> Gasto de Scrap de Materiales $4</p>
</li>
<li>
<p><strong>Cr.</strong> Inventario de Materias Primas $4  (<a href="https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com">Wall Street Prep</a>)</p>
</li>
</ul>
<blockquote>
<p><em>“El ajuste por inventario deteriorado o scrap se debita a gasto y acredita inventario”</em> (<a href="https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com">Wall Street Prep</a>)</p>
</blockquote>
<h3>2.3. Emisión adicional de materiales</h3>
<p><strong>Cuándo</strong>: Al reemitir las 2 unidades faltantes.</p>
<p><strong>Asiento contable generado</strong>:</p>
<ul>
<li>
<p><strong>Dr.</strong> WIP $4</p>
</li>
<li>
<p><strong>Cr.</strong> Inventario de Materias Primas $4  (<a href="https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com">Universal CPA Review</a>)</p>
</li>
</ul>
<blockquote>
<p><em>“Cada emisión real de material a producción crea el asiento WIP vs. Inventario”</em> (<a href="https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com">Patriot Software</a>)</p>
</blockquote>
<h3>2.4. Recepción de producto terminado</h3>
<p><strong>Cuándo</strong>: Al completar y verificar n unidades de shampoo aptas para almacén.</p>
<p><strong>Asiento contable generado</strong>:</p>
<ul>
<li>
<p><strong>Dr.</strong> Inventario de Productos Terminados $350</p>
</li>
<li>
<p><strong>Cr.</strong> WIP $350  (<a href="https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com">Patriot Software</a>)</p>
</li>
</ul>
<blockquote>
<p><em>“Al finalizar producción, se reclasifica WIP a Inventario de FG”</em> (<a href="https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com">Patriot Software</a>)</p>
</blockquote>
<h3>2.5. Desperdicio de producto terminado</h3>
<p><strong>Cuándo</strong>: Al detectar la 1 u. de shampoo defectuosa en inspección final.</p>
<p><strong>Asiento contable generado</strong>:</p>
<ul>
<li>
<p><strong>Dr.</strong> Gasto de Scrap de FG $3.54</p>
</li>
<li>
<p><strong>Cr.</strong> Inventario de Productos Terminados $3.54  (<a href="https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com">Viindoo</a>)</p>
</li>
</ul>
<blockquote>
<p><em>“En manufactura, el scrap de FG se registra debitando la cuenta de gastos de scrap y acreditando Inventario FG”</em> (<a href="https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com">Viindoo</a>)</p>
</blockquote>
<hr>
<h2>¿Por qué en estos momentos y no antes?</h2>
<ol>
<li>
<p><strong>Orden de Compra</strong> es sólo un compromiso, no un evento financiero hasta su <strong>recepción</strong> (<a href="https://www.bill.com/learning/accounts-payable-journal-entry?utm_source=chatgpt.com">BILL</a>).</p>
</li>
<li>
<p>La <strong>contabilización</strong> ocurre cuando cambia un activo (inventario) o una obligación (CXP), o cuando se incurre en un gasto (scrap).</p>
</li>
<li>
<p>Cada asiento es <strong>inmutable</strong>: no se adelanta ni retrasa; sigue el flujo físico y legal de bienes y pagos.</p>
</li>
</ol>
<hr>
<p><strong>Con este esquema</strong> podrás implementar en tu app full-stack:</p>
<ul>
<li>
<p><strong>Eventos</strong> → generación de asientos automáticamente</p>
</li>
<li>
<p><strong>Cuentas</strong>: inventario, CXP, WIP, FG, scrap expense</p>
</li>
<li>
<p><strong>Asientos</strong>: header + líneas (<code inline="">debit</code>/<code inline="">credit</code>) en el momento exacto de cada cambio físico o financiero.</p>
</li>
</ul>
<p>Así verás reflejado el <strong>ciclo completo</strong> (compra, producción, scrap, pago) siguiendo la contabilidad por partida doble.</p></body></html><!--EndFragment-->
</body>
</html>A continuación tienes un **tutorial paso a paso**, sin código, que muestra **cuándo** y **cómo** se generan los asientos contables (header + líneas) y cómo se ven afectadas las cuentas en cada fase de:

1. **Compra de materiales** (orden–recepción–pago)  
2. **Producción de shampoo** (emisión–desperdicio–recepción–desperdicio final)  

---

## Resumen rápido  
- **Compras**: No se contabiliza al crear la OC, sino al **recibir** (“ingreso a almacén”) y al **pagar** la factura.  
- **Producción**: Materiales → **WIP** al emitir; gasto de **scrap** (desperdicio) al ocurrir; Producto terminado → **Inventario FG** al recibir; gasto de scrap FG al desperdiciar unidades terminadas.  
- Cada evento crea **un solo asiento** con dos o más líneas (`debit`/`credit`) que siempre cuadran.

---

## 1. Escenario: Compra de 3 materiales al mismo proveedor

| Material | Cantidad | Precio Unitario | Subtotal |
|----------|---------:|----------------:|---------:|
| A        |    10    |       \$5       |   \$50   |
| B        |    20    |       \$8       |  \$160   |
| C        |    15    |      \$10       |  \$150   |
| **Total**|          |                 |  **\$360** |

### 1.1. Recepción en almacén  
**Cuándo**: Cuando el almacén registra el ingreso físico de la mercancía.  

**Asiento contable generado**:  
- **Dr.** Inventario de Materiales \$360  
- **Cr.** Cuentas por Pagar \$360  ([[Ramp](https://ramp.com/blog/accounts-payable-journal-entry?utm_source=chatgpt.com)](https://ramp.com/blog/accounts-payable-journal-entry?utm_source=chatgpt.com))  

> *“Cuando se registra una factura de proveedor, Cuentas por Pagar se acredita y la cuenta de inventario (u otro gasto) se debita”* ([[AccountingCoach](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com)](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com))  

### 1.2. Pago al proveedor  
**Cuándo**: Al emitir el pago (transferencia/ticket).  

**Asiento contable generado**:  
- **Dr.** Cuentas por Pagar \$360  
- **Cr.** Banco/Efectivo \$360  ([[AccountingCoach](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com)](https://www.accountingcoach.com/accounts-payable/explanation?utm_source=chatgpt.com))  

> *“Cuando se paga una factura, Cuentas por Pagar se debita y la cuenta de efectivo se acredita”* ([[Investopedia](https://www.investopedia.com/terms/a/accountspayable.asp?utm_source=chatgpt.com)](https://www.investopedia.com/terms/a/accountspayable.asp?utm_source=chatgpt.com))  

---

## 2. Escenario: Producción de shampoo con 4 materiales

Supongamos que la **Orden de Producción** usa:

| Componente | Cantidad Requerida | Costo Unitario | Subtotal |
|------------|------------------:|---------------:|---------:|
| M1         |    100 unidades   |       \$1       |   \$100   |
| M2         |     50 unidades   |       \$2       |   \$100   |
| M3         |    200 unidades   |      \$0.50     |   \$100   |
| M4         |     10 unidades   |       \$5       |    \$50   |
| **Total**  |                   |                 |  **\$350** |

Además:  
- Durante emisión al piso, se desperdician **2 unidades de M2** (\$2×2=\$4) y se emiten **2 adicionales** (\$4 más).  
- Al final, de las **n unidades** de FG se desperdicia **1 unidad** (costo estimado \$3.54).

### 2.1. Emisión de materias primas a producción  
**Cuándo**: Al dispensar materiales al área de producción.  

**Asiento contable generado**:  
- **Dr.** WIP (Work-in-Process) \$350  
- **Cr.** Inventario de Materias Primas \$350  ([[Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com)](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))  

> *“Para reclasificar materias primas a WIP, se debita WIP y se acredita Inventario de materias primas”* ([[Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com)](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))  

### 2.2. Desperdicio en emisión  
**Cuándo**: Inmediatamente al detectar la falla de 2 u. de M2.  

**Asiento contable generado**:  
- **Dr.** Gasto de Scrap de Materiales \$4  
- **Cr.** Inventario de Materias Primas \$4  ([[Wall Street Prep](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com)](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com))  

> *“El ajuste por inventario deteriorado o scrap se debita a gasto y acredita inventario”* ([[Wall Street Prep](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com)](https://www.wallstreetprep.com/knowledge/inventory-write-off/?utm_source=chatgpt.com))  

### 2.3. Emisión adicional de materiales  
**Cuándo**: Al reemitir las 2 unidades faltantes.  

**Asiento contable generado**:  
- **Dr.** WIP \$4  
- **Cr.** Inventario de Materias Primas \$4  ([[Universal CPA Review](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com)](https://www.universalcpareview.com/ask-joey/what-is-the-journal-entry-to-reclass-items-from-raw-materials-to-wip/?utm_source=chatgpt.com))  

> *“Cada emisión real de material a producción crea el asiento WIP vs. Inventario”* ([[Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com)](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))  

### 2.4. Recepción de producto terminado  
**Cuándo**: Al completar y verificar n unidades de shampoo aptas para almacén.  

**Asiento contable generado**:  
- **Dr.** Inventario de Productos Terminados \$350  
- **Cr.** WIP \$350  ([[Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com)](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))  

> *“Al finalizar producción, se reclasifica WIP a Inventario de FG”* ([[Patriot Software](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com)](https://www.patriotsoftware.com/blog/accounting/recording-inventory-journal-entries/?utm_source=chatgpt.com))  

### 2.5. Desperdicio de producto terminado  
**Cuándo**: Al detectar la 1 u. de shampoo defectuosa en inspección final.  

**Asiento contable generado**:  
- **Dr.** Gasto de Scrap de FG \$3.54  
- **Cr.** Inventario de Productos Terminados \$3.54  ([[Viindoo](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com)](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com))  

> *“En manufactura, el scrap de FG se registra debitando la cuenta de gastos de scrap y acreditando Inventario FG”* ([[Viindoo](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com)](https://viindoo.com/documentation/17.0/applications/finance/accounting-and-invoicing/inventory/accounting-for-inventory-scrap.html?utm_source=chatgpt.com))  

---

## ¿Por qué en estos momentos y no antes?  
1. **Orden de Compra** es sólo un compromiso, no un evento financiero hasta su **recepción** ([[BILL](https://www.bill.com/learning/accounts-payable-journal-entry?utm_source=chatgpt.com)](https://www.bill.com/learning/accounts-payable-journal-entry?utm_source=chatgpt.com)).  
2. La **contabilización** ocurre cuando cambia un activo (inventario) o una obligación (CXP), o cuando se incurre en un gasto (scrap).  
3. Cada asiento es **inmutable**: no se adelanta ni retrasa; sigue el flujo físico y legal de bienes y pagos.

---

Para los módulos que se tienen implementados en el momento estas son las cuentas esenciales para la parte contable:


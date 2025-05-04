Moving materials to the "almacén de pérdidas" (loss warehouse) does not immediately trigger financial loss recognition. This movement is an internal logistical step to segregate damaged goods for further evaluation. Financial adjustments are typically made during the final scrapping process, after appropriate approvals and assessments.([[LinkedIn](https://www.linkedin.com/pulse/sap-ewm-posting-changes-step-by-step-guide-internal-movements-k-bsnqe?utm_source=chatgpt.com)][1], [[SAP Help Portal](https://help.sap.com/doc/saphelp_snc70/7.0/en-US/7a/aba841c1dae034e10000000a1550b0/content.htm?utm_source=chatgpt.com)][2])

### 📋 Workflow for Handling Damaged Materials

1. **Identification**: Damaged materials are discovered during routine operations.

2. **Segregation**: The damaged items are moved from the general warehouse to the loss warehouse to prevent contamination or confusion with usable stock.

3. **Assessment**: A quality control team evaluates the damaged goods to determine if any can be salvaged or must be scrapped.([[LinkedIn](https://www.linkedin.com/pulse/sap-ewm-posting-changes-step-by-step-guide-internal-movements-k-bsnqe?utm_source=chatgpt.com)][1])

4. **Approval**: A formal approval process is initiated for items deemed unsalvageable, often involving documentation and authorization from designated personnel.([[LinkedIn](https://www.linkedin.com/advice/1/your-warehouse-cluttered-damaged-inventory-nbmxf?utm_source=chatgpt.com)][3])

5. **Scrapping**: Approved items are removed from the loss warehouse and scrapped. This step includes updating inventory records and posting the financial loss in the accounting system.

6. **Disposal**: The physical disposal of the scrapped materials is carried out following environmental and regulatory guidelines.([[Supply Chain Pro](https://paksupplychain.blogspot.com/2012/06/scrapping-write-off-in-sap-inventory.html?utm_source=chatgpt.com)][4])

Implementing this workflow ensures that the loss warehouse does not become overstocked and that financial records accurately reflect inventory losses.

[1]: https://www.linkedin.com/pulse/sap-ewm-posting-changes-step-by-step-guide-internal-movements-k-bsnqe?utm_source=chatgpt.com "SAP EWM Posting Changes: A Step-by-Step Guide to Internal ..."
[2]: https://help.sap.com/doc/saphelp_snc70/7.0/en-US/7a/aba841c1dae034e10000000a1550b0/content.htm?utm_source=chatgpt.com "Scrapping - Goods Issue - SAP Help Portal"
[3]: https://www.linkedin.com/advice/1/your-warehouse-cluttered-damaged-inventory-nbmxf?utm_source=chatgpt.com "Efficiently Manage Damaged Warehouse Inventory - LinkedIn"
[4]: https://paksupplychain.blogspot.com/2012/06/scrapping-write-off-in-sap-inventory.html?utm_source=chatgpt.com "Scrapping / Write Off in SAP - Inventory Management"

---

In enterprise resource planning (ERP) systems like SAP and Oracle, both **adjustment orders** and **disposal orders** are utilized to manage inventory, particularly when handling damaged or obsolete materials. Here's how each functions:



### 🛠️ Adjustment Orders

**Purpose**: To rectify discrepancies between physical inventory and system records, often due to damage, loss, or errors.

* **SAP**: Adjustment orders are executed using movement types such as `551` for scrapping, which records the removal of damaged goods from inventory and posts the corresponding financial entries.

* **Oracle**: Inventory adjustments are performed through miscellaneous transaction types, allowing for the increase or decrease of inventory quantities, with reasons documented for audit and financial purposes.

---

### 🗑️ Disposal Orders

**Purpose**: To manage the physical removal and proper disposal of inventory items that are no longer usable or required.

* **SAP**: Disposal orders, such as waste disposal orders, are used to plan and execute the removal of waste materials, ensuring compliance with environmental regulations and internal policies.

* **Oracle**: Disposal tasks are part of the inventory management process, where items marked for disposal are tracked until they are physically removed, and the system is updated accordingly to reflect the disposal.

---

### ✅ Best Practices

* **Segregation**: Initially, move damaged items to a designated "quarantine" or "loss" storage location to prevent their use and to assess their condition.

* **Assessment**: Evaluate the items to determine if they can be repaired, returned, or need to be scrapped.

* **Approval**: Implement an approval workflow for adjustments and disposals to ensure accountability and compliance with company policies.

* **Documentation**: Maintain detailed records of all adjustments and disposals, including reasons, quantities, and responsible personnel, to support audits and financial reporting.

By utilizing both adjustment and disposal orders appropriately, organizations can maintain accurate inventory records, ensure compliance with regulations, and manage their resources effectively.

## Idea Inicial

considere al principio asignar un numero de lote al momento de ingreso a almacen. este enfoque es correcto al consultar la literatura.
lo segungo fue asignar este lote con el mismo id del documento de orden de compra asociada o orden de produccion en caso de producto terminado.
sin embargo, aunque esta idea tiene ventajas, no es como lo implementan en los softwares grandes, ya que tocaria asignarle el mismo lote a todos
los items de una orden de compra y esto impide manejar fechas de vencimiento por separado para cada material entre otros inconvenientes de este
tipo. Al final la mejor solución es simplemente crear una clase Lote. los detalles sobre como implementar esta clase se detallan a continuacion,
donde 3 posibilidades de pusieron a consideración y se escogió la mejor.

## Comparación de enfoques para referenciar OC vs OP en la entidad **Lote**

### 1. Un solo campo `String sourceDocumentId` (enfoque polimórfico simple)  
- **Descripción**: almacenas un único identificador (p. ej. `"OC-123"` o `"OP-456"`) sin clave foránea. ([[Stack Overflow](https://stackoverflow.com/questions/1049510/how-do-i-express-a-polymorphic-association-in-jpa?utm_source=chatgpt.com)](https://stackoverflow.com/questions/1049510/how-do-i-express-a-polymorphic-association-in-jpa?utm_source=chatgpt.com))  
- **Ventajas**:  
  - Muy sencillo de implementar: solo un atributo.  
- **Desventajas**:  
  - **Sin integridad referencial**: la base de datos no puede aplicar `FOREIGN KEY`, dependes de la aplicación para no insertar valores inválidos ([[Database Administrators Stack Exchange](https://dba.stackexchange.com/questions/54664/polymorphic-association-is-it-bad?utm_source=chatgpt.com)](https://dba.stackexchange.com/questions/54664/polymorphic-association-is-it-bad?utm_source=chatgpt.com)).  
  - **Dificultad de consultas**: las `JOIN` basadas en `String` son propensas a errores y lentas en grandes volúmenes de datos.  
  - **Antipatrón EAV**: se parece al modelo “Entidad-Atributo-Valor”, considerado un antipatrón por su complejidad y falta de validación de esquema ([[Database Administrators Stack Exchange](https://dba.stackexchange.com/questions/131116/best-practise-for-polymorphic-associations-in-mysql)](https://dba.stackexchange.com/questions/131116/best-practise-for-polymorphic-associations-in-mysql)).

### 2. Herencia con estrategia SINGLE_TABLE  
- **Descripción**: defines una clase abstracta `Lote` y subclases `LoteCompra`, `LoteProduccion`, usando `@Inheritance(SINGLE_TABLE)` y `@DiscriminatorColumn`. ([[Baeldung](https://www.baeldung.com/hibernate-inheritance?utm_source=chatgpt.com)](https://www.baeldung.com/hibernate-inheritance?utm_source=chatgpt.com))  
- **Ventajas**:  
  - Permite relaciones tipadas en cada subclase:  
    ```java
    @ManyToOne OrdenCompra ordenCompra;  // en LoteCompra  
    @ManyToOne OrdenProduccion ordenProduccion;  // en LoteProduccion
    ```  
  - Hibernate maneja la carga polimórfica automáticamente.  
- **Desventajas**:  
  - **Tabla muy ancha**: incluye columnas de ambas subclases, generando muchos campos nulos ([[Thorben Janssen](https://thorben-janssen.com/complete-guide-inheritance-strategies-jpa-hibernate/?utm_source=chatgpt.com)](https://thorben-janssen.com/complete-guide-inheritance-strategies-jpa-hibernate/?utm_source=chatgpt.com)).  
  - **Complicación de esquema**: cambios en una subclase afectan a toda la tabla, y los campos específicos no pueden ser `NOT NULL` sin romper otras filas.  
  - **Sobrecarga de discriminador**: añade una columna extra y lógica de mapeo para identificar el tipo concreto ([[Hibernate](https://discourse.hibernate.org/t/polymorphic-associations-with-hibernate-and-relational-database/2272?utm_source=chatgpt.com)](https://discourse.hibernate.org/t/polymorphic-associations-with-hibernate-and-relational-database/2272?utm_source=chatgpt.com)).

### 3. Dos **FK opcionales** (`ordenCompra` y `ordenProduccion`)  
- **Descripción**: una sola entidad `Lote` con dos atributos:  
  ```java
  @ManyToOne OrdenCompra ordenCompra;      // FK opcional
  @ManyToOne OrdenProduccion ordenProduccion;  // FK opcional
  ```  
- **Ventajas**:  
  - **Integridad referencial**: cada relación se valida en BD con `FOREIGN KEY`. ([[Database Administrators Stack Exchange](https://dba.stackexchange.com/questions/54664/polymorphic-association-is-it-bad?utm_source=chatgpt.com)](https://dba.stackexchange.com/questions/54664/polymorphic-association-is-it-bad?utm_source=chatgpt.com))  
  - **Esquema claro y plano**: no hay columnas nulas masivas; solo dos FKs, y la aplicación asegura que **solo uno** esté poblado por registro. ([[Thorben Janssen](https://thorben-janssen.com/best-practices-many-one-one-many-associations-mappings/?utm_source=chatgpt.com)](https://thorben-janssen.com/best-practices-many-one-one-many-associations-mappings/?utm_source=chatgpt.com))  
  - **Consultas eficientes**: `JOIN` directas a tablas `orden_compra` u `orden_produccion` según corresponda. ([[Thorben Janssen](https://thorben-janssen.com/polymorphic-association-mappings-of-independent-classes/)](https://thorben-janssen.com/polymorphic-association-mappings-of-independent-classes/))  
  - **Flexibilidad**: si en el futuro añades otro tipo de documento (p. ej. `NotaCredito`), solo agregas otro FK opcional sin reestructurar todo.  

---

## Recomendación

Para un sistema de compras y producción **estable** y con **mínima complejidad**, la opción **(3) Dos FK opcionales** es la más equilibrada y robusta:  
- Garantiza **integridad** y **rendimiento** en la base de datos.  
- Evita el exceso de columnas nulas de `SINGLE_TABLE` y la fragilidad del enfoque de `String` polimórfico.  
- Sigue las buenas prácticas de JPA/Hibernate de usar asociaciones **Many-to-One** clásicas.  

Con este diseño se consigue un modelo sencillo, mantenible y alineado con los ERP líderes que aprovecha al máximo las capacidades de mi RDBMS y de JPA.
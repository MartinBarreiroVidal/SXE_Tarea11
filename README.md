# Tarea 11 - ParguelaPlus S.L.

### Ejercicio 1: Dependencias de Facturación:

![alt text](<Capturas/Captura desde 2026-11-19 10-40-57.png>)

### Ejercicio 2: Configuración:

Configuración ParguelaPlus:
![alt text](<Capturas/Captura desde 2026-11-19 11-00-30.png>)

Configuración Facturación:
![alt text](<Capturas/Captura desde 2026-11-19 11-32-42.png>)

Configuración Banco:
![alt text](<Capturas/Captura desde 2026-11-19 11-15-32.png>)

Funciones Contables del usuario Administrador:
![alt text](<Capturas/Captura desde 2026-11-25 13-35-40.png>)


### Ejercicio 3: Importación:

Tendremos que importar las etiquetas.csv, para ello, entraremos en Contactos - Configuración - Etiquetas de contacto. Pulsaremos en el engranaje - Importar registros y subimos el .csv

![alt text](<Capturas/Captura desde 2026-11-25 13-56-49.png>)

También habrá que importar empresas_autonomos.csv, es lo mismo, ahora en Contactos y directamente al engranaje

![alt text](<Capturas/Captura desde 2026-11-25 14-07-04.png>)


De la misma forma importaremos personas_contacto.csv

![alt text](<Capturas/Captura desde 2026-11-25 14-11-14.png>)

También importaremos categorias_producto.csv en Inventario - Configuración - Categorías de producto, después en el engranaje importaremos los registros.

![alt text](<Capturas/Captura desde 2026-11-25 14-14-48.png>)

Por último nos queda el último archivo de importación (05_productos.csv). Para sacar los ID externos de los impuestos tendremos que ir a Facturación - Configuración - Impuestos.
Seleccionaremos el IVA 21 % de bienes, el 21 % de servicios y el 4 %, tanto de ventas
como de compras:

![alt text](<Capturas/Captura desde 2026-11-25 14-24-23.png>)

Después de seleccionar los impuestos, pulsaremos en 3. Acciones - Exportar y pegaremos nuestro archivo 05_productos.csv:

![alt text](<Capturas/Captura desde 2026-11-25 14-27-32.png>)
![alt text](<Capturas/Captura desde 2026-11-25 14-30-50.png>)


### Ejercicio 4: Numeración:

Antes de emitir la primera factura hice un duplicado preventivo de la base de datos llamado odoo_parguela_antes_facturas desde el gestor de bases de datos.

![alt text](<Capturas/Captura desde 2026-12-01 10-06-02.png>)

En  Facturación - Clientes - Facturas - Nuevo. Crearemos las facturas una por una con sus datos y orden, sacando estos datos del apartado "Facturas emitidas" del excel.

![alt text](<Capturas/Captura desde 2026-11-26 09-55-35.png>)

### Ejercicio 5: Facturas

Lista de facturas emitidas con los números seguidos:
![alt text](<Capturas/Captura desde 2026-11-26 09-55-35.png>)

Imprimimos la factura F2026-0101:
![alt text](<Capturas/Captura desde 2026-11-26 10-47-39.png>)

Rango de equivalencia de la factura F2026-0102 (Ferretería O Castro):
![alt text](<Capturas/Captura desde 2026-11-26 10-52-15.png>)

Factura F2026-0103 con el IVA 0% intracomunitario y total 1.750,00 €:
![alt text](<Capturas/Captura desde 2026-11-26 10-55-13.png>)

Facturas recibidas con las referencias:
![alt text](<Capturas/Captura desde 2026-11-26 11-03-02.png>)

Facturas a retención de IRPF en negativo:
![alt text](<Capturas/Captura desde 2026-11-26 11-06-13.png>)

### Ejercicio 6: Exportación y Verificación

#### Verificación de registros exportados (Origen vs. Odoo)

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes** | 8 | 8 | Coincide.   Todas las empresas y autónomos clientes se importaron y exportaron correctamente.  |
| **Proveedores** | 5 | 5 | Coincide.    Los 4 proveedores empresa y la autónoma (Marta Gómez Fernández) están registrados. |
| **Personas de contacto** | 12 | 12 | Coincide.     Las 12 personas físicas están  vinculadas a sus empresas. |
| **Productos** | 12 | 12 | Coincide.    Los 12 artículos del catálogo. |
| **Facturas emitidas** | 6 | 6 | Coincide.  Numeradas  desde "F2026-0101" a "F2026-0106", sumando 10.575,00 € de base imponible y **12.340,72 €** de total factura. |
| **Facturas recibidas** | 5 | 5 | Coincide.     Registradas con sus 5 referencias de proveedor|

#### Comprobación de Contactos y  Minimización de Datos del RGPD

**Comprobación de contactos**: Comprobé al azar tres clientes del archivo exportado contra el Excel original (Distribuciones Atlántico S.L., Ferretería O Castro y Tecnologias do Minho Lda.) y vi que sus NIF, direcciones y teléfonos coinciden correctamente.

**Archivo para la gestoría** (clientes_gestoria_rgpd.csv): Para pasarle el listado de clientes a la gestoría externa exporté solo Nombre, NIF, Calle, C.P. y Ciudad.


### Ejercicio 7: Módulo Adicional

**Por qué?**: Como ParguelaPlus vende equipos e instalaciones a otras empresas y centros, no necesita una caja de Punto de venta de tienda ni tiene tantos trabajadores como para necesitar "Empleados". En cambio, instalar **Proyectos** viene genial para organizar las instalaciones y tareas de soporte de cada cliente.

**Datos introducidos:** Se creó el proyecto **Implantación Red Local - Daniel Castelao** vinculado como facturable al cliente Academia Castelao S.Coop., con las etapas "Pendiente", "En Progreso" y "Hecho", y las tareas "Instalación switch 24 puertos" y "Configuración router".

![alt text](<Capturas/Captura desde 2026-12-01 09-34-39.png>)

### Copia Final:

Backup realizado "backup_odooparguela_MartínBarreiro.zip" entregado el 1/12/26

### Incidencias:


| Fecha | Problema | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 28/11/2026 | Error al importar `02_empresas_autonomos.csv`: no encontraba la provincia `'A Coruña'` ni las etiquetas. | Todavía no había subido las etiquetas y Odoo guarda A Coruña con otro nombre interno. | Importar primero `01_etiquetas.csv` y usar los IDs externos de provincia (`base.state_es_c` y `base.state_es_po`) y de etiquetas (`category_id/id`). |
| 29/11/2026 | En la factura de "Ferretería O Castro" no se aplicaba el recargo de equivalencia del 5,2 %. | Se me olvidó ponerle el recargo en la ficha del cliente y activar que se aplique solo. | Asignar la posición fiscal "Recargo de Equivalencia" al cliente y activar "Detectar automáticamente" en su configuración. |
| 29/11/2026 | En las líneas de factura no aparecía el desplegable para elegir el producto. | Odoo trae esa columna escondida por defecto. | Activar la columna "Producto" desde el menú de opciones situado a la derecha de "Importe". |
| 30/11/2026 | Al exportar facturas con "Quiero actualizar datos" no aparecían los campos de base imponible ni total. | Odoo esconde los totales porque los calcula solos a partir de las líneas y no se pueden importar a mano. | Exportar los campos editables de cabecera (`name`, `partner_id`, `ref`, `invoice_date`) y verificar los totales en la vista de lista. |


### Declaración de Uso de IA

Usé Gemini para importar al VSCode los archivos .csv, para la localización de algunos menús, incidencias, estructuras de tablas en el readme y para subir el proyecto a GitHub desde VSCode.

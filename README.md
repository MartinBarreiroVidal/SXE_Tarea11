# Tarea 11 - ParguelaPlus S.L.

### Ejercicio 1: Dependencias de Facturación:

![alt text](<Capturas/Captura desde 2026-11-19 10-40-57.png>)

Al instalar el módulo "Facturación" (account) junto con la localización española, quedan instalados estos módulos y dependencias principales:

- Facturación (account)
- Configuración base (base_setup, base)
- Incorporación / Onboarding (onboarding)
- Productos y unidades de medida (product, uom)
- Contabilidad analítica (analytic)
- Portal de clientes (portal)
- Correo y resúmenes (digest, mail)
- Pagos (payment, account_payment)
- España - Contabilidad y Plan General Contable (l10n_es)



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

Una vez preparados los datos en `05_productos.csv`, importamos las 14 referencias reales de la hoja *Productos* (ajustando después la unidad en horas para `SV-001` y la composición del pack `KIT-001`):
![alt text](<Capturas/Captura de pantalla 2026-12-02 205325.png>)

Comprobamos en la ficha de `HW-001` que se han cargado bien su precio (`899,00 €`), su coste (`640,00 €`), sus impuestos y su proveedor:
![alt text](<Capturas/Captura de pantalla 2026-12-02 205652.png>)

### Ejercicio 4: Numeración:

Antes de emitir la primera factura hice un duplicado preventivo de la base de datos llamado odoo_parguela_antes_facturas desde el gestor de bases de datos.

![alt text](<Capturas/Captura desde 2026-12-01 10-06-02.png>)

Creamos y confirmamos las facturas de octubre de la hoja *Facturas emitidas*. En el caso de `F2026-0103` (Ferretería O Castro), Odoo aplica automáticamente el IVA del 21 % junto con el recargo de equivalencia del 5,2 %:
![alt text](<Capturas/Captura de pantalla 2026-12-02 211435.png>)

Una vez confirmadas las 6 facturas de octubre (`F2026-0101` a `F2026-0106`), comprobamos en la vista lista que coinciden todos los clientes, fechas e importes (base total `9.140,00 €` y total con impuestos `10.537,50 €`):
![alt text](<Capturas/Captura de pantalla 2026-12-02 213225.png>)

### Ejercicio 5: Facturas

Lista de facturas emitidas confirmadas con los números seguidos (`F2026-0101` a `F2026-0106`, base total `9.140,00 €` y total `10.537,50 €`):
![alt text](<Capturas/Captura de pantalla 2026-12-02 220514.png>)

Recargo de equivalencia del 5,2 % aplicado en la factura `F2026-0103` ("Ferretería O Castro", total `875,58 €`):
![alt text](<Capturas/Captura de pantalla 2026-12-02 220300.png>)

Factura intracomunitaria `F2026-0104` ("Tecnologias do Minho Lda.", total `2.154,00 €`) con IVA al 0 %:
![alt text](<Capturas/Captura de pantalla 2026-12-02 220347.png>)

Lista de las 5 facturas recibidas confirmadas con sus referencias (`Base: 6.421,00 €` y `Total: 7.489,51 €`):
![alt text](<Capturas/Captura de pantalla 2026-12-02 220028.png>)

Factura recibida `ALQ-2026-10` (*Inmobiliaria Bouzas S.L.*, total `918,00 €`) con IVA del 21 % y retención de IRPF del 19 % en negativo:
![alt text](<Capturas/Captura de pantalla 2026-12-02 215335.png>)


### Ejercicio 6: Exportación y Verificación

Exportamos desde Odoo los listados de clientes, proveedores, personas de contacto, productos, facturas emitidas y facturas recibidas, y comprobamos los registros y totales reales frente a las hojas de `datos_parguelaplus.xlsx`:

| Entidad | Registros en Excel | Registros en Odoo | Importe base real | Total con impuestos | ¿Coincide con la hoja? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Clientes | 8 | 8 | — | — | Sí |
| Proveedores | 5 | 5 | — | — | Sí |
| Personas de contacto | 12 | 12 | — | — | Sí |
| Productos y servicios | 14 | 14 | — | — | Sí |
| Facturas emitidas (octubre 2026) | 6 | 6 | 9.140,00 € | 10.537,50 € | Sí (clientes, líneas y bases) |
| Facturas recibidas (octubre 2026) | 5 | 5 | 6.421,00 € | 7.489,51 € | Sí |

Todos los registros, productos, precios, clientes, proveedores y bases imponibles (`9.140,00 €` en facturas emitidas y `6.421,00 €` en recibidas) coinciden exactamente con los datos de `datos_parguelaplus.xlsx`.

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

# EcoBottle AR | Marketing Analytics & Data Warehouse

Proyecto integrador de **Introducción al Marketing Online y los Negocios Digitales**. Se desarrolla un mini ecosistema de datos para EcoBottle AR, una empresa ficticia que comercializa botellas reutilizables a través de canales online y tiendas físicas.

El proyecto transforma datos operacionales en un **Data Warehouse con modelo dimensional (esquema estrella)** y genera tablas analíticas que alimentan un dashboard comercial desarrollado en **Power BI**.

---

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Caso de negocio](#caso-de-negocio)
- [Tecnologías](#tecnologías)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Arquitectura y flujo de datos](#arquitectura-y-flujo-de-datos)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Modelo dimensional](#modelo-dimensional)
- [Diccionario de datos](#diccionario-de-datos)
- [Supuestos y reglas de negocio](#supuestos-y-reglas-de-negocio)
- [Consultas clave e indicadores](#consultas-clave-e-indicadores)
- [Data Marts](#data-marts)
- [Dashboard](#dashboard)
- [Consideraciones y posibles mejoras](#consideraciones-y-posibles-mejoras)

---

## Objetivo

Diseñar e implementar un flujo de trabajo de datos que integre información comercial online y offline para obtener indicadores útiles para la toma de decisiones del área de Marketing y Comercial.

El proceso contempla:

1. Lectura de archivos CSV de origen.
2. Transformación y organización de los datos mediante SQL.
3. Construcción de dimensiones y tablas de hechos bajo un modelo estrella.
4. Cálculo de indicadores y generación de Data Marts.
5. Exportación de las tablas del Data Warehouse a CSV.
6. Visualización de los resultados mediante un dashboard en Power BI.

Los indicadores principales son:

- Ventas totales.
- Usuarios activos.
- Ticket promedio.
- Net Promoter Score (NPS).
- Ventas por provincia.
- Ranking mensual de productos.

## Caso de negocio

**EcoBottle AR** comercializa dos productos reutilizables:

- Classic A.
- Sport B.

La empresa opera mediante dos canales:

- **ONLINE:** ventas realizadas por la tienda online. Los pagos pueden efectuarse con tarjeta o Mercado Pago y los pedidos se envían mediante servicios de correo.
- **OFFLINE:** ventas realizadas en cuatro tiendas físicas ubicadas en Buenos Aires (BA), Córdoba (CBA), Santa Fe (SF) y Mendoza (MZA). Las operaciones se registran en un sistema POS.

Además, la empresa realiza campañas de marketing digital para atraer visitas a su sitio web, registra sesiones de navegación y envía encuestas de satisfacción a sus clientes.

La información permite analizar el comportamiento de las ventas, la actividad digital, la distribución geográfica de los pedidos, el desempeño de los productos y la satisfacción de los clientes.

## Tecnologías

| Herramienta | Utilización |
|---|---|
| Python | Ejecución del proceso de construcción y exportación del Data Warehouse. |
| DuckDB | Motor SQL utilizado para consultar los CSV y construir las tablas. |
| SQL | Creación de dimensiones, hechos, consultas analíticas y Data Marts. |
| Power BI | Desarrollo del dashboard y visualización de los KPIs. |
| Git y GitHub | Control de versiones y almacenamiento del proyecto. |
| CSV | Formato de los datos de entrada y de las tablas exportadas. |
| Mermaid | Representación del modelo dimensional en el archivo Markdown generado. |

La dependencia de Python utilizada por el proyecto se encuentra especificada en `requirements.txt`.

## Estructura del repositorio

```text
practica-imond/
│
├── assets/
│   ├── DER.png
│   └── dashboard.png
│
├── raw/
│   ├── address.csv
│   ├── channel.csv
│   ├── customer.csv
│   ├── nps_response.csv
│   ├── payment.csv
│   ├── product.csv
│   ├── product_category.csv
│   ├── province.csv
│   ├── sales_order.csv
│   ├── sales_order_item.csv
│   ├── shipment.csv
│   ├── store.csv
│   └── web_session.csv
│
├── sql/
│   ├── 01_dimensiones.sql
│   ├── 02_hechos.sql
│   ├── 03_consultas.sql
│   └── datamart.sql
│
├── dw/
│   ├── dim_*.csv
│   ├── fact_*.csv
│   ├── dm_*.csv
│   └── modelo_estrella.md
│
├── generator/
│   ├── generate_raw.py
│   ├── validate_raw.py
│   └── README.md
│
├── dashboard.pbix
├── requirements.txt
├── run_sql.py
└── README.md
```

**Descripción de las carpetas y archivos principales:**

- `raw/`: contiene los 13 archivos CSV originales. Se utilizan como fuente de datos y no se modifican durante las transformaciones.
- `sql/`: contiene los scripts SQL que construyen las dimensiones, las tablas de hechos, las consultas de análisis y los Data Marts.
- `dw/`: contiene los CSV resultantes del proceso, junto con el diagrama del modelo estrella. Se regenera al ejecutar `run_sql.py`.
- `assets/`: almacena recursos gráficos del proyecto, como el DER de origen y la captura del dashboard.
- `generator/`: incluye los scripts utilizados para generar y validar los datos de muestra.
- `run_sql.py`: coordina la ejecución de los scripts SQL, la exportación de tablas y la generación del diagrama.
- `warehouse.duckdb`: base de datos DuckDB creada durante la ejecución. Se genera localmente y no es necesario versionarla.
- `dashboard.pbix`: archivo del dashboard desarrollado en Power BI.

## Arquitectura y flujo de datos

El proceso sigue una secuencia ELT (extracción, transformación y carga):

```mermaid
flowchart TD
    A["Archivos CSV originales<br/>Carpeta raw/"] --> B["Python + DuckDB<br/>run_sql.py"]
    B --> C["Vistas del esquema raw"]
    C --> D["Scripts SQL"]
    D --> E["Dimensiones y tablas de hechos"]
    E --> F["Consultas analíticas"]
    F --> G["Data Marts"]
    G --> H["Exportación CSV<br/>Carpeta dw/"]
    H --> I["Power BI"]
    I --> J["Dashboard comercial"]
```

1. **Extracción:** se leen los archivos CSV ubicados en `raw/` y se exponen como vistas dentro del esquema `raw` de DuckDB.
2. **Transformación:** los scripts SQL limpian, relacionan y organizan la información para construir las dimensiones y los hechos.
3. **Carga:** las tablas se almacenan en la base local `warehouse.duckdb`.
4. **Preparación analítica:** se ejecutan las consultas de control y se generan los Data Marts.
5. **Exportación:** las tablas creadas se guardan como archivos CSV dentro de `dw/`.
6. **Visualización:** Power BI utiliza los CSV exportados como fuente para construir el dashboard.

## Instalación y ejecución

### Requisitos previos

- Python 3.9 o superior.
- Git.
- Power BI Desktop para abrir y actualizar el archivo `dashboard.pbix`.
- Terminal o consola de comandos.

### 1. Clonar el repositorio

```bash
git clone https://github.com/lizmartinez-droid/practica-imond.git
cd practica-imond
```

### 2. Crear y activar un entorno virtual

Crear el entorno:

```bash
python -m venv .venv
```

Activarlo según el sistema operativo:

**Windows (CMD):**

```bat
.venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3. Instalar las dependencias

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

El archivo `requirements.txt` especifica DuckDB como dependencia del proyecto.

### 4. Ejecutar la construcción del Data Warehouse

Desde la carpeta raíz del repositorio, ejecutar:

```bash
python run_sql.py
```

El script realiza las siguientes tareas:

1. Reinicia la base `warehouse.duckdb` y los archivos de salida anteriores.
2. Lee los CSV de `raw/` y crea las vistas correspondientes.
3. Ejecuta los archivos SQL de la carpeta `sql/` en orden alfabético.
4. Muestra en la terminal los resultados de las consultas `SELECT`.
5. Exporta las tablas generadas a archivos CSV dentro de `dw/`.
6. Genera o actualiza `dw/modelo_estrella.md` a partir de las claves primarias y foráneas del modelo.

Si ocurre un error durante la ejecución, el proceso informa el archivo SQL y la sentencia en la que se produjo. Una vez corregido, se puede volver a ejecutar el comando para reconstruir la base desde cero.

> **Importante:** `run_sql.py` vuelve a generar la base y la carpeta `dw/`. Por eso, cualquier cambio manual realizado en los CSV exportados se perderá al ejecutar nuevamente el proceso. Las modificaciones de la lógica deben realizarse en los scripts SQL.


### 5. Abrir y actualizar el dashboard

Abrir `dashboard.pbix` con Power BI Desktop.

Los archivos CSV que alimentan las visualizaciones se encuentran en `dw/`. Si se vuelve a ejecutar el proceso de Python y se regeneran esos archivos, actualizar el modelo desde Power BI mediante **Inicio → Actualizar**.

Si se abre el proyecto en otra computadora, puede ser necesario volver a configurar las rutas de origen de los CSV para que apunten a la carpeta `dw/` de esa instalación.

### Modos adicionales de ejecución

Para explorar las tablas originales sin construir el Data Warehouse:

```bash
python run_sql.py --explorar
```

Este modo permite consultar las vistas `raw` y revisar sus columnas. Si no se dispone de conexión a internet, el script ofrece una consola SQL en la terminal.

Para construir el Data Warehouse y abrir la interfaz de DuckDB:

```bash
python run_sql.py --ui
```

La interfaz web de DuckDB requiere conexión a internet. Si no está disponible, el programa permite continuar desde la consola.

## Modelo dimensional

Se implementó un modelo dimensional de tipo **esquema estrella**, siguiendo el enfoque de Kimball. El modelo organiza la información en:

- **Dimensiones:** describen el contexto de análisis, como fecha, cliente, producto, canal, ubicación y otros atributos.
- **Hechos:** registran eventos medibles del negocio, como ventas, ítems vendidos, pagos, envíos, sesiones web y respuestas NPS.
- **Data Marts:** reúnen indicadores agregados para facilitar el consumo desde Power BI.

### Granularidad de las tablas de hechos

| Tabla | Granularidad: qué representa cada fila |
|---|---|
| `fact_sales` | Un pedido o venta. |
| `fact_sales_item` | Un ítem o producto incluido en un pedido. |
| `fact_payment` | Un registro de pago asociado a un pedido. |
| `fact_shipment` | Un envío asociado a un pedido. |
| `fact_web_session` | Una sesión de navegación web. |
| `fact_nps` | Una respuesta individual a una encuesta NPS. |

### Diagrama del modelo estrella

El siguiente diagrama corresponde al modelo generado por `run_sql.py` y documentado en [`dw/modelo_estrella.md`](./dw/modelo_estrella.md).

```mermaid
erDiagram
    dim_carrier ||--o{ fact_shipment : "carrier_key"
    dim_channel ||--o{ fact_nps : "channel_id"
    dim_channel ||--o{ fact_payment : "channel_id"
    dim_channel ||--o{ fact_sales : "channel_id"
    dim_channel ||--o{ fact_sales_item : "channel_id"
    dim_channel ||--o{ fact_shipment : "channel_id"
    dim_customer ||--o{ fact_nps : "customer_id"
    dim_customer ||--o{ fact_payment : "customer_id"
    dim_customer ||--o{ fact_sales : "customer_id"
    dim_customer ||--o{ fact_sales_item : "customer_id"
    dim_customer ||--o{ fact_shipment : "customer_id"
    dim_customer ||--o{ fact_web_session : "customer_id"
    dim_date ||--o{ fact_nps : "date_id"
    dim_date ||--o{ fact_payment : "date_id"
    dim_date ||--o{ fact_sales : "date_id"
    dim_date ||--o{ fact_sales_item : "date_id"
    dim_date ||--o{ fact_shipment : "delivered_date_id"
    dim_date ||--o{ fact_shipment : "shipped_date_id"
    dim_date ||--o{ fact_web_session : "date_id"
    dim_device ||--o{ fact_web_session : "device_key"
    dim_location ||--o{ fact_sales : "location_id"
    dim_location ||--o{ fact_sales_item : "location_id"
    dim_payment_method ||--o{ fact_payment : "payment_method_key"
    dim_product ||--o{ fact_sales_item : "product_key"
    dim_store ||--o{ fact_sales : "store_id"
    dim_store ||--o{ fact_sales_item : "store_id"
    dim_traffic_source ||--o{ fact_web_session : "traffic_source_key"
    fact_sales ||--o{ fact_payment : "order_id"
    fact_sales ||--o{ fact_sales_item : "order_id"
    fact_sales ||--o{ fact_shipment : "order_id"
    dim_carrier {
        INTEGER carrier_key PK
        VARCHAR carrier
    }
    dim_channel {
        INTEGER channel_id PK
        VARCHAR code
        VARCHAR name
    }
    dim_customer {
        INTEGER customer_id PK
        VARCHAR email
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR phone
        VARCHAR status
        TIMESTAMP created_at
    }
    dim_date {
        INTEGER date_id PK
        DATE full_date
        INTEGER day
        INTEGER month
        INTEGER year
        INTEGER quarter
    }
    dim_device {
        INTEGER device_key PK
        VARCHAR device
    }
    dim_location {
        INTEGER location_id PK
        VARCHAR address_line
        VARCHAR city
        VARCHAR province_name
        VARCHAR province_code
        VARCHAR postal_code
        VARCHAR country_code
    }
    dim_payment_method {
        INTEGER payment_method_key PK
        VARCHAR method
    }
    dim_product {
        INTEGER product_key PK
        INTEGER product_id
        VARCHAR sku
        VARCHAR name
        VARCHAR category
        VARCHAR family
        DECIMAL list_price
    }
    dim_store {
        INTEGER store_id PK
        VARCHAR store_name
        INTEGER address_id
        VARCHAR city
        VARCHAR province_name
    }
    dim_traffic_source {
        INTEGER traffic_source_key PK
        VARCHAR source
    }
    dm_nps_mensual {
        INTEGER year
        INTEGER month
        VARCHAR periodo_str
        VARCHAR channel_name
        DOUBLE nps_score
    }
    dm_ranking_productos {
        INTEGER year
        INTEGER month
        VARCHAR periodo_str
        VARCHAR product_name
        DECIMAL total_ingresos
    }
    dm_usuarios_activos {
        INTEGER year
        INTEGER month
        VARCHAR periodo_str
        VARCHAR traffic_source
        BIGINT usuarios_activos
    }
    dm_ventas_provincia {
        VARCHAR province_name
        DECIMAL total_ventas
    }
    dm_ventas_resumen {
        INTEGER year
        INTEGER month
        VARCHAR periodo_str
        VARCHAR channel_name
        DECIMAL total_ventas
        BIGINT total_pedidos
        DOUBLE ticket_promedio
    }
    fact_nps {
        BIGINT nps_id PK
        INTEGER date_id FK
        INTEGER customer_id FK
        INTEGER channel_id FK
        SMALLINT score
        VARCHAR comment
        TIMESTAMP responded_at
    }
    fact_payment {
        BIGINT payment_id PK
        BIGINT order_id FK
        INTEGER date_id FK
        INTEGER customer_id FK
        INTEGER channel_id FK
        INTEGER payment_method_key FK
        VARCHAR status
        DECIMAL amount
        TIMESTAMP paid_at
        VARCHAR transaction_ref
    }
    fact_sales {
        BIGINT order_id PK
        INTEGER date_id FK
        INTEGER customer_id FK
        INTEGER channel_id FK
        INTEGER location_id FK
        INTEGER store_id FK
        TIMESTAMP order_date
        VARCHAR status
        VARCHAR currency_code
        DECIMAL subtotal
        DECIMAL tax_amount
        DECIMAL shipping_fee
        DECIMAL total_amount
    }
    fact_sales_item {
        BIGINT order_item_id PK
        BIGINT order_id FK
        INTEGER date_id FK
        INTEGER customer_id FK
        INTEGER channel_id FK
        INTEGER location_id FK
        INTEGER store_id FK
        INTEGER product_key FK
        VARCHAR status
        INTEGER quantity
        DECIMAL unit_price
        DECIMAL discount_amount
        DECIMAL line_total
    }
    fact_shipment {
        BIGINT shipment_id PK
        BIGINT order_id FK
        INTEGER customer_id FK
        INTEGER channel_id FK
        INTEGER carrier_key FK
        INTEGER shipped_date_id FK
        INTEGER delivered_date_id FK
        VARCHAR tracking_number
        VARCHAR status
        TIMESTAMP shipped_at
        TIMESTAMP delivered_at
        INTEGER delivery_days
    }
    fact_web_session {
        BIGINT session_id PK
        INTEGER date_id FK
        INTEGER customer_id FK
        INTEGER traffic_source_key FK
        INTEGER device_key FK
        TIMESTAMP started_at
        TIMESTAMP ended_at
        INTEGER duration_minutes
    }
```

### Dimensiones

| Tabla | Clave primaria | Atributos principales | Descripción |
|---|---|---|---|
| `dim_date` | `date_id` | `full_date`, `day`, `month`, `year`, `quarter` | Calendario para analizar la información por día, mes, trimestre y año. |
| `dim_channel` | `channel_id` | `code`, `name` | Canal de venta, por ejemplo ONLINE u OFFLINE. |
| `dim_customer` | `customer_id` | `email`, `first_name`, `last_name`, `phone`, `status`, `created_at` | Datos descriptivos de los clientes. |
| `dim_location` | `location_id` | `address_line`, `city`, `province_name`, `province_code`, `postal_code`, `country_code` | Dirección normalizada y ubicación geográfica. |
| `dim_product` | `product_key` | `product_id`, `sku`, `name`, `category`, `family`, `list_price` | Productos y su clasificación. `product_key` es una clave subrogada y `product_id` conserva el identificador de origen. |
| `dim_store` | `store_id` | `store_name`, `address_id`, `city`, `province_name` | Tiendas físicas y su ubicación. |
| `dim_traffic_source` | `traffic_source_key` | `source` | Origen del tráfico web. |
| `dim_device` | `device_key` | `device` | Tipo de dispositivo utilizado en las sesiones. |
| `dim_payment_method` | `payment_method_key` | `method` | Método utilizado para realizar el pago. |
| `dim_carrier` | `carrier_key` | `carrier` | Empresa transportista del envío. |

### Tablas de hechos

| Tabla | Clave primaria | Claves foráneas principales | Métricas y atributos |
|---|---|---|---|
| `fact_sales` | `order_id` | `date_id`, `customer_id`, `channel_id`, `location_id`, `store_id` | `subtotal`, `tax_amount`, `shipping_fee`, `total_amount`, `status`, `currency_code`, `order_date`. |
| `fact_sales_item` | `order_item_id` | `order_id`, `date_id`, `customer_id`, `channel_id`, `location_id`, `store_id`, `product_key` | `quantity`, `unit_price`, `discount_amount`, `line_total`, `status`. |
| `fact_payment` | `payment_id` | `order_id`, `date_id`, `customer_id`, `channel_id`, `payment_method_key` | `amount`, `status`, `paid_at`, `transaction_ref`. |
| `fact_shipment` | `shipment_id` | `order_id`, `customer_id`, `channel_id`, `carrier_key`, `shipped_date_id`, `delivered_date_id` | `status`, `tracking_number`, `shipped_at`, `delivered_at`, `delivery_days`. |
| `fact_web_session` | `session_id` | `date_id`, `customer_id`, `traffic_source_key`, `device_key` | `started_at`, `ended_at`, `duration_minutes`. |
| `fact_nps` | `nps_id` | `date_id`, `customer_id`, `channel_id` | `score`, `comment`, `responded_at`. |

## Diccionario de datos

El diccionario describe las tablas que componen el Data Warehouse. Los tipos corresponden a los definidos en los scripts SQL.

### Dimensiones

<details>
<summary><strong>dim_date — Calendario</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `date_id` | INTEGER | PK. Identificador de fecha con formato AAAAMMDD. |
| `full_date` | DATE | Fecha completa. |
| `day` | INTEGER | Día del mes. |
| `month` | INTEGER | Número de mes. |
| `year` | INTEGER | Año. |
| `quarter` | INTEGER | Trimestre. |

</details>

<details>
<summary><strong>dim_channel — Canales de venta</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `channel_id` | INTEGER | PK. Identificador del canal. |
| `code` | VARCHAR(20) | Código único del canal. |
| `name` | VARCHAR(50) | Nombre descriptivo. |

</details>

<details>
<summary><strong>dim_customer — Clientes</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `customer_id` | INTEGER | PK. Identificador del cliente. |
| `email` | VARCHAR(120) | Email único, puede ser NULL. |
| `first_name` | VARCHAR(80) | Nombre. |
| `last_name` | VARCHAR(80) | Apellido. |
| `phone` | VARCHAR(30) | Teléfono, puede ser NULL. |
| `status` | CHAR(1) | Estado de la cuenta: A (activo) o I (inactivo). |
| `created_at` | TIMESTAMP | Fecha y hora de alta. |

</details>

<details>
<summary><strong>dim_location — Ubicaciones y direcciones</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `location_id` | INTEGER | PK. Identificador de dirección, proveniente de `address_id`. |
| `address_line` | VARCHAR(120) | Primera línea de la dirección. |
| `city` | VARCHAR(80) | Ciudad. |
| `province_name` | VARCHAR(50) | Nombre de la provincia. |
| `province_code` | VARCHAR(10) | Código de provincia. |
| `postal_code` | VARCHAR(20) | Código postal. |
| `country_code` | CHAR(2) | Código de país. |

</details>

<details>
<summary><strong>dim_product — Productos</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `product_key` | INTEGER | PK. Clave subrogada generada en el DW. |
| `product_id` | INTEGER | Identificador natural del producto en origen. |
| `sku` | VARCHAR | Código SKU. |
| `name` | VARCHAR | Nombre del producto. |
| `category` | VARCHAR | Categoría del producto (por ejemplo, Classic o Sport). |
| `family` | VARCHAR | Familia o categoría padre (por ejemplo, Bottles). |
| `list_price` | DECIMAL(12,2) | Precio de lista. |

</details>

<details>
<summary><strong>dim_store — Tiendas</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `store_id` | INTEGER | PK. Identificador de la tienda. |
| `store_name` | VARCHAR(80) | Nombre de la tienda. |
| `address_id` | INTEGER | Identificador de la dirección asociada. |
| `city` | VARCHAR(80) | Ciudad de la tienda. |
| `province_name` | VARCHAR(50) | Provincia de la tienda. |

</details>

<details>
<summary><strong>dim_traffic_source — Origen del tráfico</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `traffic_source_key` | INTEGER | PK. Clave subrogada. |
| `source` | VARCHAR(50) | Fuente de tráfico; los valores nulos de origen se representan como `unknown`. |

</details>

<details>
<summary><strong>dim_device — Dispositivos</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `device_key` | INTEGER | PK. Clave subrogada. |
| `device` | VARCHAR(30) | Tipo de dispositivo; los valores nulos se representan como `unknown`. |

</details>

<details>
<summary><strong>dim_payment_method — Métodos de pago</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `payment_method_key` | INTEGER | PK. Clave subrogada. |
| `method` | VARCHAR(20) | Método de pago; los valores nulos se representan como `unknown`. |

</details>

<details>
<summary><strong>dim_carrier — Transportistas</strong></summary>

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `carrier_key` | INTEGER | PK. Clave subrogada. |
| `carrier` | VARCHAR(40) | Transportista; los valores nulos se representan como `unknown`. |

</details>

### Hechos

<details>
<summary><strong>fact_sales — Ventas / pedidos</strong></summary>

**Grano:** una fila por pedido.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `order_id` | BIGINT | PK. Identificador del pedido. |
| `date_id` | INTEGER | FK a `dim_date`. Fecha del pedido. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente. |
| `channel_id` | INTEGER | FK a `dim_channel`. Canal de venta. |
| `location_id` | INTEGER | FK a `dim_location`. Dirección asociada al envío o retiro. |
| `store_id` | INTEGER | FK a `dim_store`. Tienda física; puede ser NULL para ventas online. |
| `order_date` | TIMESTAMP | Fecha y hora del pedido. |
| `status` | VARCHAR(20) | Estado del pedido. |
| `currency_code` | CHAR(3) | Moneda de la operación. |
| `subtotal` | DECIMAL(12,2) | Importe antes de impuestos y envío. |
| `tax_amount` | DECIMAL(12,2) | Importe de impuestos. |
| `shipping_fee` | DECIMAL(12,2) | Costo de envío. |
| `total_amount` | DECIMAL(12,2) | Importe total del pedido. |

</details>

<details>
<summary><strong>fact_sales_item — Detalle de ventas</strong></summary>

**Grano:** una fila por producto incluido en un pedido.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `order_item_id` | BIGINT | PK. Identificador del ítem. |
| `order_id` | BIGINT | FK a `fact_sales`. Pedido al que pertenece. |
| `date_id` | INTEGER | FK a `dim_date`. Fecha del pedido. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente. |
| `channel_id` | INTEGER | FK a `dim_channel`. Canal. |
| `location_id` | INTEGER | FK a `dim_location`. Ubicación asociada. |
| `store_id` | INTEGER | FK a `dim_store`. Tienda, puede ser NULL. |
| `product_key` | INTEGER | FK a `dim_product`. Producto vendido. |
| `status` | VARCHAR(20) | Estado del pedido. |
| `quantity` | INTEGER | Unidades del producto. Debe ser mayor que cero. |
| `unit_price` | DECIMAL(12,2) | Precio unitario. |
| `discount_amount` | DECIMAL(12,2) | Descuento aplicado a la línea. |
| `line_total` | DECIMAL(12,2) | Total de la línea: cantidad × precio unitario − descuento. |

</details>

<details>
<summary><strong>fact_payment — Pagos</strong></summary>

**Grano:** una fila por registro de pago.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `payment_id` | BIGINT | PK. Identificador del pago. |
| `order_id` | BIGINT | FK a `fact_sales`. Pedido asociado. |
| `date_id` | INTEGER | FK a `dim_date`. Fecha de pago; puede ser NULL si no se concretó. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente. |
| `channel_id` | INTEGER | FK a `dim_channel`. Canal. |
| `payment_method_key` | INTEGER | FK a `dim_payment_method`. Método de pago. |
| `status` | VARCHAR(20) | Estado: PENDING, PAID, FAILED o REFUNDED. |
| `amount` | DECIMAL(12,2) | Importe del pago. |
| `paid_at` | TIMESTAMP | Fecha y hora de pago; puede ser NULL. |
| `transaction_ref` | VARCHAR(80) | Referencia de la transacción; puede ser NULL. |

</details>

<details>
<summary><strong>fact_shipment — Envíos</strong></summary>

**Grano:** una fila por envío.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `shipment_id` | BIGINT | PK. Identificador del envío. |
| `order_id` | BIGINT | FK a `fact_sales`. Pedido asociado. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente. |
| `channel_id` | INTEGER | FK a `dim_channel`. Canal. |
| `carrier_key` | INTEGER | FK a `dim_carrier`. Transportista. |
| `shipped_date_id` | INTEGER | FK a `dim_date`. Fecha de despacho; puede ser NULL. |
| `delivered_date_id` | INTEGER | FK a `dim_date`. Fecha de entrega; puede ser NULL. |
| `tracking_number` | VARCHAR(60) | Código de seguimiento; puede ser NULL. |
| `status` | VARCHAR(20) | Estado: READY, SHIPPED, DELIVERED o CANCELLED. |
| `shipped_at` | TIMESTAMP | Fecha y hora de despacho. |
| `delivered_at` | TIMESTAMP | Fecha y hora de entrega. |
| `delivery_days` | INTEGER | Días transcurridos entre despacho y entrega. |

</details>

<details>
<summary><strong>fact_web_session — Sesiones web</strong></summary>

**Grano:** una fila por sesión de navegación.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `session_id` | BIGINT | PK. Identificador de sesión. |
| `date_id` | INTEGER | FK a `dim_date`. Fecha de inicio de sesión. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente identificado; puede ser NULL para visitantes anónimos. |
| `traffic_source_key` | INTEGER | FK a `dim_traffic_source`. Origen del tráfico. |
| `device_key` | INTEGER | FK a `dim_device`. Dispositivo. |
| `started_at` | TIMESTAMP | Inicio de la sesión. |
| `ended_at` | TIMESTAMP | Fin de la sesión; puede ser NULL. |
| `duration_minutes` | INTEGER | Duración en minutos; queda NULL si no hay hora de finalización. |

</details>

<details>
<summary><strong>fact_nps — Respuestas de satisfacción</strong></summary>

**Grano:** una fila por respuesta de encuesta.

| Campo | Tipo | Clave / descripción |
|---|---|---|
| `nps_id` | BIGINT | PK. Identificador de respuesta. |
| `date_id` | INTEGER | FK a `dim_date`. Fecha de respuesta. |
| `customer_id` | INTEGER | FK a `dim_customer`. Cliente; puede ser NULL si la respuesta es anónima. |
| `channel_id` | INTEGER | FK a `dim_channel`. Canal asociado. |
| `score` | SMALLINT | Puntaje de 0 a 10. |
| `comment` | VARCHAR | Comentario opcional. |
| `responded_at` | TIMESTAMP | Fecha y hora de respuesta. |

</details>

### Data Marts

| Tabla | Granularidad | Contenido |
|---|---|---|
| `dm_ventas_resumen` | Mes y canal | Ventas totales, cantidad de pedidos y ticket promedio. |
| `dm_usuarios_activos` | Mes y fuente de tráfico | Cantidad de clientes identificados activos. |
| `dm_nps_mensual` | Mes y canal | Índice NPS mensual. |
| `dm_ventas_provincia` | Provincia | Importe total de ventas por provincia. |
| `dm_ranking_productos` | Mes y producto | Ingresos generados por cada producto. |

## Supuestos y reglas de negocio

Los siguientes criterios se utilizan para interpretar los datos y calcular los indicadores:

### Ventas y pedidos

- Se consideran ventas efectivas los pedidos con estado `PAID` o `FULFILLED`.
- Los pedidos `CREATED`, `CANCELLED` y `REFUNDED` no se incluyen en el total de ventas.
- El importe utilizado para el KPI de ventas es `total_amount`, que incluye subtotal, impuestos y costo de envío.
- El ticket promedio se calcula como el importe total de ventas dividido por la cantidad de pedidos considerados dentro del mismo período y filtros.
- Los importes se expresan en pesos argentinos (ARS), de acuerdo con los datos de origen.

### Productos

- El catálogo contiene dos productos: Classic A y Sport B.
- La jerarquía de categorías se aplana en `dim_product`: se conserva la categoría del producto y su familia o categoría padre.
- El ingreso por producto se calcula a partir de `line_total` de los ítems pertenecientes a pedidos efectivos.

### Canales y tiendas

- `ONLINE` identifica las ventas realizadas por internet.
- `OFFLINE` identifica las ventas realizadas en tiendas físicas.
- Los pedidos online no tienen `store_id`.
- En las compras realizadas en una tienda, la dirección asociada representa la ubicación del punto de venta.

### Ubicación geográfica

- La provincia se obtiene relacionando la dirección asociada al pedido con la provincia correspondiente.
- Para el análisis de ventas por provincia se utiliza la ubicación vinculada a `shipping_address_id` del pedido, representada mediante `location_id` en `fact_sales`.
- Los registros sin una provincia asociada pueden no aparecer en una agrupación geográfica basada en un `JOIN` con la dimensión de ubicación.

### Usuarios activos y sesiones

- La actividad digital se obtiene de `web_session`.
- Se considera usuario activo a un cliente identificado que registra al menos una sesión en el período.
- Se utiliza `COUNT(DISTINCT customer_id)` para evitar contar varias veces a una misma persona que tuvo más de una sesión.
- Las sesiones anónimas tienen `customer_id` nulo y no se contabilizan como usuarios identificados en el Data Mart de usuarios activos.
- Las fuentes de tráfico y los dispositivos nulos se normalizan con el valor `unknown`.

### NPS

- El puntaje de las encuestas va de 0 a 10.
- Se consideran **promotores** quienes responden 9 o 10.
- Se consideran **pasivos** quienes responden 7 u 8.
- Se consideran **detractores** quienes responden entre 0 y 6.
- El NPS se calcula como el porcentaje de promotores menos el porcentaje de detractores.
- El resultado se expresa en una escala de -100 a 100.
- Las respuestas anónimas pueden formar parte del cálculo del NPS, ya que el identificador del cliente no es obligatorio.

### Fechas

- La dimensión calendario se genera para el período comprendido entre el 01/01/2024 y el 30/09/2025.
- Las sesiones se asignan a la fecha de inicio (`started_at`).
- Los pedidos se asignan a la fecha de creación (`order_date`).
- Las respuestas NPS se asignan a la fecha de respuesta (`responded_at`).
- Los pagos y envíos contemplan sus respectivas fechas de pago, despacho y entrega.

## Consultas clave e indicadores

Las consultas principales se encuentran en [`sql/03_consultas.sql`](./sql/03_consultas.sql). A continuación se describe la lógica de cada KPI.

### 1. Ventas totales

Suma el importe total de los pedidos efectivos. Permite analizar la evolución de los ingresos y comparar el rendimiento por período y canal.

```sql
SELECT
    SUM(total_amount) AS ventas_totales
FROM fact_sales
WHERE status IN ('PAID', 'FULFILLED');
```

**Fórmula:**

`Ventas totales = SUM(total_amount)`

### 2. Usuarios activos

Cuenta clientes únicos que registraron al menos una sesión web en el período seleccionado.

```sql
SELECT
    d.year,
    d.month,
    COUNT(DISTINCT ws.customer_id) AS usuarios_activos
FROM fact_web_session ws
JOIN dim_date d ON ws.date_id = d.date_id
GROUP BY d.year, d.month
ORDER BY d.year, d.month;
```

**Fórmula:**

`Usuarios activos = COUNT(DISTINCT customer_id)`

### 3. Ticket promedio

Representa el importe promedio por pedido efectivo. Para un período y conjunto de filtros, se calcula dividiendo las ventas totales por la cantidad de pedidos.

```sql
SELECT
    SUM(total_amount) / NULLIF(COUNT(order_id), 0) AS ticket_promedio
FROM fact_sales
WHERE status IN ('PAID', 'FULFILLED');
```

**Fórmula:**

`Ticket promedio = Ventas totales / Cantidad de pedidos efectivos`

### 4. Net Promoter Score (NPS)

Mide la satisfacción y predisposición de los clientes a recomendar la marca.

```sql
SELECT
    ROUND(
        (
            COUNT(*) FILTER (WHERE score >= 9) * 100.0 / COUNT(*)
        ) -
        (
            COUNT(*) FILTER (WHERE score <= 6) * 100.0 / COUNT(*)
        ),
        2
    ) AS nps
FROM fact_nps;
```

**Fórmula:**

`NPS = % Promotores - % Detractores`

El resultado puede variar entre -100 y 100. Los pasivos (puntajes 7 y 8) se incluyen en el total de respuestas, pero no se suman como promotores ni como detractores.

### 5. Ventas por provincia

Agrupa las ventas efectivas según la provincia vinculada a la dirección del pedido.

```sql
SELECT
    l.province_name,
    SUM(f.total_amount) AS ventas_totales
FROM fact_sales f
JOIN dim_location l ON f.location_id = l.location_id
WHERE f.status IN ('PAID', 'FULFILLED')
GROUP BY l.province_name
ORDER BY ventas_totales DESC;
```

### 6. Ranking mensual por producto

Suma los ingresos de los ítems vendidos por producto y mes. Se consideran únicamente los pedidos efectivos.

```sql
SELECT
    d.year,
    d.month,
    p.name AS producto,
    SUM(i.line_total) AS ingresos
FROM fact_sales_item i
JOIN fact_sales f ON i.order_id = f.order_id
JOIN dim_product p ON i.product_key = p.product_key
JOIN dim_date d ON f.date_id = d.date_id
WHERE f.status IN ('PAID', 'FULFILLED')
GROUP BY d.year, d.month, p.name
ORDER BY d.year, d.month, ingresos DESC;
```

## Data Marts

Los Data Marts son tablas agregadas que simplifican el consumo de la información en la herramienta de visualización. Se crean desde `sql/datamart.sql` y se exportan a la carpeta `dw/`.

| Archivo CSV | Indicador / análisis | Campos principales |
|---|---|---|
| `dm_ventas_resumen.csv` | Evolución de ventas y ticket promedio | Año, mes, período, canal, ventas, pedidos y ticket promedio. |
| `dm_usuarios_activos.csv` | Usuarios activos por mes y fuente | Año, mes, período, fuente de tráfico y usuarios activos. |
| `dm_nps_mensual.csv` | Evolución del NPS | Año, mes, período, canal y NPS. |
| `dm_ventas_provincia.csv` | Distribución geográfica de ventas | Provincia y ventas totales. |
| `dm_ranking_productos.csv` | Ranking de productos por mes | Año, mes, período, producto e ingresos. |

Los Data Marts permiten que Power BI trabaje con información previamente agrupada, evitando repetir las transformaciones principales dentro del dashboard.

## Dashboard

El dashboard de **EcoBottle AR** fue desarrollado en Power BI y está orientado al seguimiento de los principales indicadores comerciales y de marketing.

### Captura del dashboard

![Dashboard de EcoBottle AR](./assets/dashboard.png)

### Indicadores principales

El tablero presenta cuatro tarjetas de resumen:

| Indicador | Qué muestra |
|---|---|
| **Ventas totales** | Importe total de las ventas efectivas del período y filtros seleccionados. |
| **Ticket promedio** | Importe promedio por pedido efectivo. |
| **Usuarios activos** | Cantidad de clientes únicos que registraron actividad web. |
| **Índice de satisfacción** | Resultado del NPS, calculado a partir de promotores y detractores. |

### Visualizaciones

| Visualización | Objetivo |
|---|---|
| Suma de ventas por provincia | Comparar la distribución geográfica de los ingresos. |
| Satisfacción del cliente | Observar la evolución del NPS a lo largo del tiempo. |
| Ranking de productos más vendidos | Comparar el desempeño comercial de Classic A y Sport B. |
| Evolución de ventas | Analizar la variación de los ingresos en el tiempo. |
| Actividad de usuarios activos | Identificar cambios en la cantidad de usuarios activos. |
| Ventas por canal | Comparar el aporte de los canales online y offline. |
| Origen del tráfico web | Reconocer qué fuentes generan las sesiones del sitio. |

### Filtros disponibles

El dashboard permite segmentar la información mediante:

- **Canal:** online u offline.
- **Año:** período anual.
- **Producto:** producto seleccionado.
- **Provincia:** ubicación geográfica.

Los filtros permiten analizar los indicadores desde distintas perspectivas y comparar el comportamiento comercial según el canal, el período, el producto y la ubicación.

## Consideraciones y posibles mejoras

El desarrollo deja una estructura preparada para ampliar el análisis comercial. Algunas mejoras posibles son:

- Incorporar un selector de fechas con mayor granularidad (día, mes y año).
- Diferenciar en el análisis de actividad digital a los usuarios identificados y las sesiones anónimas.
- Incorporar métricas de conversión entre sesiones web y pedidos.
- Analizar métodos de pago y estados de las transacciones.
- Medir tiempos promedio de despacho y entrega.
- Profundizar el análisis de NPS por producto y canal.
- Incorporar comparaciones interanuales y variaciones porcentuales entre períodos.

---

**Proyecto académico — Introducción al Marketing Online y los Negocios Digitales.**  
**Caso de estudio: EcoBottle AR.**
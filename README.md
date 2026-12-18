<div align="center">

# Data Warehouse Hospitalario

**Solución de inteligencia de negocios** que integra las compras y el inventario de medicamentos de un hospital para analizarlos en Power BI.

[Arquitectura](#arquitectura) · [Modelo dimensional](#modelo-dimensional) · [Proceso ETL](#proceso-etl) · [Cómo ejecutarlo](#cómo-ejecutarlo)

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-ETL-5C2D91?logo=visualstudio&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![T-SQL](https://img.shields.io/badge/T--SQL-Modelado%20dimensional-336791)

</div>

## Contexto

Proyecto académico que cubre el ciclo completo de un data warehouse: base de datos transaccional, áreas intermedias, modelo dimensional, proceso ETL y reporte. Trabaja con **datos ficticios** generados para el proyecto.

## El problema

En la base transaccional, la información de medicamentos, proveedores, almacenes, áreas y compras está repartida en 12 tablas. Responder cuánto stock hay de un medicamento o cuánto se le compró a cada proveedor exige cruzarlas una y otra vez.

## La solución

- **Carga por capas:** los datos pasan por Stage y ODS antes de llegar al data warehouse, sin afectar la base de origen.
- **Modelo dimensional:** 7 dimensiones y 2 tablas de hechos, una para compras y otra para inventario.
- **ETL automatizado en SSIS:** un paquete de control ejecuta la extracción, la transformación y la carga en orden.
- **Reporte en Power BI:** stock por medicamento y total comprado por medicamento y proveedor, con filtros por proveedor, medicamento y mes.

## Arquitectura

```mermaid
flowchart LR
  A[("Hospital<br/>base transaccional")] -- "Extract" --> B[("Stage")]
  B -- "Transform" --> C[("ODS")]
  C -- "Load" --> D[("Data Warehouse")]
  D --> E["Reporte<br/>Power BI"]
```

## Modelo dimensional

```mermaid
erDiagram
  DimFecha ||--o{ FactCompraMedicamento : ""
  DimMedicamento ||--o{ FactCompraMedicamento : ""
  DimProveedor ||--o{ FactCompraMedicamento : ""
  DimArea ||--o{ FactCompraMedicamento : ""
  DimJefeArea ||--o{ FactCompraMedicamento : ""
  DimFecha ||--o{ FactInventario : ""
  DimMedicamento ||--o{ FactInventario : ""
  DimAlmacen ||--o{ FactInventario : ""
  DimCategoria ||--o{ DimMedicamento : ""
```

| Tabla de hechos | Qué registra | Medidas principales |
|---|---|---|
| `FactCompraMedicamento` | Cada medicamento comprado | Cantidad, precio unitario, subtotal, total de compra, stock aumentado |
| `FactInventario` | Foto diaria del inventario | Stock y valor del inventario |

## Proceso ETL

| Paquete | Qué hace |
|---|---|
| `Control_Flujo.dtsx` | Ejecuta los otros tres paquetes en orden |
| `Extract (OLTP a Stage).dtsx` | Copia 11 tablas de la base transaccional a Stage |
| `Transform (Stage a ODS).dtsx` | Pasa las 11 tablas de Stage a ODS |
| `Load (ODS a DW).dtsx` | Carga dimensiones y hechos, buscando las claves sustitutas con *Lookup* |

## Datos de ejemplo

El script de datos incluye 1 500 medicamentos, 800 compras con 1 700 líneas de detalle, 200 proveedores, 15 áreas y 6 almacenes.

## Estructura del proyecto

```text
sql/                         Scripts de las bases de datos, en orden de ejecución
├── 01_Hospital.sql          Base transaccional
├── 02_Hospital_Datos.sql    Datos de ejemplo
├── 03_Hospital_Stage.sql    Área de staging
├── 04_Hospital_ODS.sql      Almacén de datos operacional
└── 05_Hospital_DW.sql       Dimensiones y hechos
etl/                         Proyecto de SSIS
Hospital_BI.pbit[1].pbix     Reporte de Power BI
Hospital_ETL.zip             Paquete original completo
```

## Cómo ejecutarlo

**Requisitos:** SQL Server, SSMS, Visual Studio con SQL Server Integration Services y Power BI Desktop.

1. Ejecutar en SSMS los scripts de la carpeta [`sql`](sql) en orden, del `01` al `05`.
2. Abrir `etl/ETL_Hospital.sln` en Visual Studio y cambiar el servidor en las conexiones de cada paquete.
3. Ejecutar `Control_Flujo.dtsx`.
4. Abrir el archivo `.pbix` en Power BI Desktop, cambiar el origen de datos por tu servidor y actualizar.

## Autor

**Roberto Torres Casapia** · Estudiante de Ingeniería de Sistemas Computacionales

[GitHub @RobertoTC04](https://github.com/RobertoTC04) · rtorrescasapia@gmail.com

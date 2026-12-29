<img src="assets/banner.svg" alt="Incremental load that copies only rows after the last watermark" width="100%">

# Azure Data Factory Pipelines

![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=flat-square)
![Azure SQL](https://img.shields.io/badge/Azure%20SQL-0078D4?style=flat-square)
![ADLS Gen2](https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=flat-square)

A collection of Azure Data Factory (ADF) pipelines that practise common data engineering patterns: incremental loads, metadata-driven copies, on-premises to cloud copies and mapping data flows.

The repo is the Git-connected source of a Data Factory. It holds JSON definitions only, no data.

## Where to look first

| Pattern | Pipelines |
|---|---|
| **Incremental load with a watermark** | `incremental_sales`, `incremental_load`, `IncrementalSalesandwatermark` |
| **Metadata-driven copy** (Get Metadata + ForEach) | `Get_Metadata_foreach`, `getmetadata copyadlstoblob using foreach` |
| **On-premises SQL Server to cloud** | `CopyOnPremSQLtoCloudSQL`, `OnPremSQL_SQL` |
| **HTTP source** | `Copyhttptoadls`, `httpsSalesraw` |
| **Control flow** (Lookup, Filter, If Condition) | `Lookup_Filter_ForEach_ifCondition`, `Lookup filter dataset` |
| **Parameterised copy** | `ParameterADLStoADLS`, `parameters` |
| **Sales mini project** (mapping data flow) | `SalesAnalyticsminiproject` |

The mapping data flows cover select, filter, sort, join, conditional split, derived column, window, aggregate and alter row.

## How the incremental load works

```mermaid
flowchart LR
    o["Lookup<br/>last watermark"] --> c["Copy only rows<br/>changed in between"]
    n["Lookup<br/>newest timestamp"] --> c
    c -->|on success| s["Stored procedure<br/>saves new watermark"]
    classDef key fill:#4FB3FF,stroke:#4FB3FF,color:#10182B,font-weight:bold
    classDef warn stroke:#4FB3FF,stroke-width:2px,stroke-dasharray:5 4
    class c key
```

Each run copies only the rows that changed since the previous run. The watermark is updated only after the copy succeeds, so a failed run is picked up again next time.

## Folders

| Folder | Content |
|---|---|
| `pipeline/` | Pipelines |
| `dataflow/` | Mapping data flows |
| `dataset/` | Dataset definitions |
| `linkedService/` | Connections to Blob Storage, ADLS Gen2, Azure SQL, SQL Server and HTTP |
| `integrationRuntime/` | Integration runtime used for the on-premises SQL Server |
| `factory/` | Factory settings |

## Use it in your own factory

1. Fork the repo and connect it to your Data Factory under **Manage > Git configuration**.
2. Change the linked services to your own storage accounts and servers, and enter your own credentials. The stored credentials do not work outside the original factory.
3. For the on-premises pipelines, install a self-hosted integration runtime.
4. For the incremental pipelines, create the watermark table and the `usp_write_watermark` stored procedure in your database.

The HTTP pipelines read sample car sales data from [srimohit/project](https://github.com/srimohit/project).

# End-to-End Supply Chain Analytics
## Python | AWS S3 | Glue Crawler | Athena (SQL) | ODBC | Power BI

---

                                                    
- **Python (pandas) :**	              Clean the data: duplicates, data types, derived columns (delivery status, profit status, shipping delay)
- **Amazon S3 :**                                             Store the cleaned file in a data lake
- **AWS Glue Crawler :**	                             Infer the schema and register a table in the Glue Data Catalog
- **Amazon Athena :** 	                                       Serverless SQL on S3 for validation and aggregation
- **ODBC :**	                                                         Connect Power BI to Athena
- **Power BI :**                                      DAX measures and an interactive 3-page dashboard


---

***Key results***

- **Total orders	:**           66K
- **Revenue :**	                $33.05M
- **Profit	:**                 $3.97M
- **Profit margin :**	          12%
- **Units sold :**	             384K
- **Late delivery %	:**          54.8%
- **On-time or early %	:**      40.8%

---


## Late % by shipping mode

  | Shipping Mode | Late % | Avg Scheduled Days | Avg Actual Days |
|---|---:|---:|---:|
| First Class | 95.3% | 1.0 | 2.0 |
| Second Class | 76.7% | 2.0 | 3.99 |
| Same Day | 46.1% | 0.0 | 0.48 |
| Standard Class | 38.1% | 4.0 | 4.0 |

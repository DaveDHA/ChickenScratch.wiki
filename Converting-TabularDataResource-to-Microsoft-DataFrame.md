# Converting TabularDataResource to Microsoft DataFrame

ChickenScratch.Interactive offers `TabularDataResource.toMsDataFrame`, which loads a [Microsoft Data Analytics DataFrame](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.analysis.dataframe?view=ml-dotnet-preview) from a `TabularDataResource`.

## Loading Packages

```FSharp
#r "nuget:ChickenScratch.Interactive"
#r "nuget:Microsoft.Data.Analysis"

open ChickenScratch
open Microsoft.Data.Analysis
```

```CSharp
#r "nuget: Microsoft.DotNet.Interactive.SqlServer, *-*"
```

```CSharp
#!connect mssql "Server=(localdb)\Sql2022Express;Database=AdventureWorksLT2019" --kernel-name advWorks
```

```Sql
#!sql-advWorks --name dbSalesOrderData

select 
    SalesOrderId, OrderDate, Status, OnlineOrderFlag, 
    SalesOrderNumber, CreditCardApprovalCode, TotalDue
from SalesLT.SalesOrderHeader hed   
```

```FSharp
#!share dbSalesOrderData --from sql-advWorks

let df = dbSalesOrderData[0] |> TabularDataResource.toMsDataFrame

df.Info().Display()
df.Description().Display()
df
```

![TabDataToDataFrame](https://github.com/user-attachments/assets/d3fe8942-fcf7-43a2-9d02-c1c240a0aa2b)

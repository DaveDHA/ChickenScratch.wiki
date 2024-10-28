# Working with TabularDataResource

## Adding packages for ChickenScratch.Interactive and Sql Server

```FSharp
#r "nuget: ChickenScratch.Interactive"

open ChickenScratch
```

```CSharp
#r "nuget: Microsoft.DotNet.Interactive.SqlServer, *-*"
```

## Connecting to the database and running a simple query

This sample makes use of the [AdventureWorks Sample Database](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms).

```CSharp
#!connect mssql --kernel-name advWorks "Data Source=(localdb)\Sql2022Express;Initial Catalog=AdventureWorksLT2019;Integrated Security=True"
```

```Sql
#!sql-advWorks --name dbProducts

select top(5) 
    prod.ProductId, 
    prod.Name as ProductName, 
    prod.Color, 
    prod.ListPrice, 
    prod.Weight, 
    prod.ProductCategoryID, 
    prod.SellStartDate, 
    cat.Name as CategoryName
from SalesLT.Product prod
    join SalesLT.ProductCategory cat on prod.ProductCategoryID = cat.ProductCategoryID
```

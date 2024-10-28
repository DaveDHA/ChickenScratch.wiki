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

## Setting up some types to work with

```FSharp
open ChickenScratch.HtmlExpressions

type Color = Black | Red | White

type Category = 
| RoadFrames = 18
| Helmets = 35
| Socks = 27

type Product = {
    Id : int
    Name : string
    Color : Color
    ListPrice : decimal
    Weight : decimal option
    SellStartDate : DateTime
    Category : Category
} with
    interface IScratchNodeSource with
        member this.GetScratchNodes() = [ tr {
            td { $"{this.Id}" }
            td { $"{this.Name}" }
            td { $"{this.Color}" }
            td { $"{this.ListPrice}" }
            td { $"{this.Weight}" }
            td { $"{this.SellStartDate}" }
            td { $"{this.Category}" }
        }]
```

##Getting strongly-typed data from the TabularDataResource

```FSharp
#!share dbProducts --from sql-advWorks --as productsData

let products = 
    productsData[0].Data
    |> Seq.map (fun row ->
            { 
                Id = row |> TabDataRow.Value "ProductId"
                Name = row |> TabDataRow.Value "ProductName"
                Color = row |> TabDataRow.UnionValue "Color"
                ListPrice = row |> TabDataRow.Value "ListPrice"
                Weight = row |> TabDataRow.OptionalValue "Weight"
                SellStartDate = row |> TabDataRow.Value "SellStartDate"
                Category = row |> TabDataRow.EnumValue "CategoryName"
            }
        )
    |> Seq.toList

table { 
    tr {
        th { "Id" }
        th { "Name" }
        th { "Color" }
        th { "ListPrice" }
        th { "Weight" }
        th { "SellStartDate" }
        th { "Category" }        
    }
    yield! products
}
```

![TabData1](https://github.com/user-attachments/assets/4f8d1ef6-f3a3-49ef-865b-419e1677330b)

Any value can be interpreted as optional, which will cause `null` to be converted to `None`.

```FSharp
printfn "%A, %A"
    (productsData[0].Data |> Seq.head |> TabDataRow.OptionalValue<int> "ProductId")
    (productsData[0].Data |> Seq.head |> TabDataRow.OptionalUnionValue<Color> "Color")
```

![TabData2](https://github.com/user-attachments/assets/2ff55963-33a3-4b7f-b872-bf587ac1dacb)

Enums can be parsed from strings, or converted from the underlying type.

```FSharp
printfn "%A, %A"
    (productsData[0].Data |> Seq.head |> TabDataRow.Value<Category> "ProductCategoryID")  
    (productsData[0].Data |> Seq.head |> TabDataRow.EnumValue<Category> "CategoryName")
```

![TabData3](https://github.com/user-attachments/assets/8a136854-f6c3-4ffa-8fb9-6c4a6a87696d)

Union types must be pascal case, but Enum types may have a different convention.  If needed, you can specify the naming convention for your enum types.  Naming conventions are found in the `ChickenScratch.Utility` namespace.

```FSharp
open ChickenScratch.Utility

type SnakeCategory =
| road_frames = 18
| helmets = 35
| socks = 27

type CamelCategory =
| roadFrames = 18
| helmets = 35
| socks = 27

printfn "%A, %A"
    (productsData[0].Data |> Seq.head |> TabDataRow.EnumValueWithConvention<SnakeCategory> SnakeCase "CategoryName")
    (productsData[0].Data |> Seq.head |> TabDataRow.EnumValueWithConvention<CamelCategory> CamelCase "CategoryName")
```







# Including Registered Formatter Content in Html Expressions

It is possible to include content formatted by the "text/html" formatter registered with the notebook in Html Expressions to mix and match with your own content with total control of the output.  The `ScratchHtml.UseFormatter` function allows this.  For any `Seq<'t>`, the `ScratchHtml.UseTabularFormatter` function will convert to a TabularDataResource and use the formatter for that.

```FSharp
#r "nuget:ChickenScratch.Interactive"
#r "nuget:Plotly.NET.Interactive"
```

```FSharp
open ChickenScratch
open ChickenScratch.HtmlExpressions
open Plotly.NET

let data = [ ("Chickens", 14) ; ("Horses", 3) ; ("Dogs", 2) ; ("Goats", 6) ]

Defaults.DefaultHeight <- 300
Defaults.DefaultWidth <- 350

let chart = 
    Chart.Pie(
        values = (data |> Seq.map snd),
        Labels = (data |> Seq.map fst)
    )    

table { 
    _class "mySample"
    style { ".mySample th { text-align: center }" }        
    thead { tr { th { "Data" } ; th { "Chart" } } }

    tr {
        td { data |> ScratchHtml.UseTabularFormatter }
        td { chart |> ScratchHtml.UseFormatter }
    }
}
```

![image](https://github.com/user-attachments/assets/6ba0be1e-b4a5-4d41-9a26-ee40fa8f87eb)


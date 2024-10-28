# HtmlExpressions in Polyglot Notebooks

## Add ChickenScratch.Interactive to your Polyglot Notebook

```fsharp
#r "nuget: ChickenScratch.Interactive"
open ChickenScratch
```

## Creating Html

### Basic Html

```fsharp
module Sample1 =
    open ChickenScratch.HtmlExpressions

    let doc = div {
        _style "border: solid 3px green ; background-color: lightgray ; color: black; padding: 10px"        
        
        h1 { "Welcome to Chicken Scratch" }

        ul {
            li { "Simple DSL for creating HTML" }
            li { "Include" ; strong { "IScratchNodeSource" } ; "types directly in your Html exressions" } 
            li { "Add content from files, strings, streams, or resources" }    
            li { "Add Base64 encoded images" }       
        }        
    }

Sample1.doc
```

![BasicHtml1](https://github.com/user-attachments/assets/774be5dc-6255-4de5-af30-b6532c4c9cbc)

You can view the Html by printing it to the console.

```FSharp
printfn "%A" Sample1.doc
```

![BasicHtml2](https://github.com/user-attachments/assets/84cd1760-0a0b-46f2-8f05-c23fea760644)

Attributes (such `_style`, `_class`, and `_height`) are prefixed with an underscore character.  Tags (such as `div`, `table`, and `h1`) and events (such as `onclick`, `onmouseup`, and `onscroll`) are not.  All are contained within the `HtmlExpressions` module.  It is recommended that you open that module only within a limited scope to prevent common name collisions.

Tags, attributes, and events can be found in the `Tags`, `Attributes`, and `Events` modules respectively.  Those modules are auto-opened with the `HtmlExpressions` module so you generally don't need to specify them, but if you are having trouble remembering exactly what that event you need is called, type `Events.` and let your code completion tool help you find it.

All string content will be encoded.  Use `RawContent` if you want to avoid encoding.

Be careful to keep your style selectors local to only the content you want to modify, or you may end up affecting other output in the notebook.

```fsharp
module Sample2 =
    open ChickenScratch.HtmlExpressions

    let doc = div {
        _id "sample2"
        style { """
                #sample2 .mainHeader { color: red }
                #sample2 li { color: green ; text-decoration: underline }
            """ }
        
        h1 { "Look at this" ; _class "mainHeader" }

        ul { 
            yield! 
                seq {1..3} 
                |> Seq.map (fun i -> li { $"Item {i}" ; if i % 2 = 0 then _style "color: yellow" })
        }

        hr { () }

        Tags.p { "This content is encoded & you can see that 1 < 2." }
        p { RawContent "This content is <strong>not</strong> encoded." }
        RawContent "<p>This content is not encoded either.</p>"
    }

Sample2.doc
```

![BasicHtml3](https://github.com/user-attachments/assets/c6e5b14d-6ac8-43a5-9dd0-16ca680a092b)

### Including `IScratchNodeSource` Items in Html Expressions

Any type that implements `IScratchNodeSource` can be dropped directly into your Html expressions.  `IScratchNodeSource` also has a registered formatter with the notebook, so objects implementing that interface can be displayed directly.

```FSharp
module Sample3 =
    open ChickenScratch.HtmlExpressions

    type EmployeeInfo = {
        Id : int
        Name : string
        Email : string
    }
    with
        interface IScratchNodeSource with
            member this.GetScratchNodes() = [ 
                EncodedContent $"{this.Id}: "
                strong { $"{this.Name} " }
                EncodedContent $"({this.Email})" 
            ]


    type OrgChartEntry = 
    | Manager of EmployeeInfo * (OrgChartEntry list)
    | WorkerBee of EmployeeInfo
    with 
        interface IScratchNodeSource with
            member this.GetScratchNodes() = 
                match this with
                | WorkerBee emp -> [ li { span { emp ; _class "workerBee" } } ]
                | Manager (mgr, emps) -> [ li { span { mgr ; _class "manager"} ; ul { yield! emps } } ]


    type Company = {
        Name : string
        OrgChart : OrgChartEntry list
    }
    with 
        interface IScratchNodeSource with
            member this.GetScratchNodes() = [ h1 { this.Name } ; ul { yield! this.OrgChart }]
```

```FSharp
open Sample3

{
    Name = "Samples Incorporated"
    OrgChart = [
        Manager ({ Id = 1 ; Name = "Molly Manager" ; Email = "theboss@Sample.com" }, [
            WorkerBee { Id = 10 ; Name = "Sammy Sampleson" ; Email = "sam@sample.com" }
            WorkerBee { Id = 11 ; Name = "Elise Example" ; Email = "elise@sample.com" }
            WorkerBee { Id = 12 ; Name = "Testy McTesterson" ; Email = "Testy@Test.com" }
        ])
    ]
}    
```
![BasicHtml4](https://github.com/user-attachments/assets/2e71a637-e5bc-417a-86ef-5e8425f0decd)

### Adding Content from Files, Strings, Streams, and Resources

`ScratchStyle`, `ScratchScript`, and `ScratchHtml` each offer the following methods:

- `FromString : String -> ScratchNode`
- `FromStream : Stream -> ScratchNode`
- `FromFile : String -> ScratchNode`
- `FromResource : Assembly -> String -> ScratchNode`

These can be used to load additional content into Html expressions.

```FSharp
module Sample4 = 
    open ChickenScratch.HtmlExpressions

    let doc = div {
        _id "sample4"
        
        ScratchStyle.FromFile "Sample.css"

        {
            Name = "Samples Incorporated"
            OrgChart = [
                Manager ({ Id = 1 ; Name = "Molly Manager" ; Email = "theboss@Sample.com" }, [
                    WorkerBee { Id = 10 ; Name = "Sammy Sampleson" ; Email = "sam@sample.com" }
                    WorkerBee { Id = 11 ; Name = "Elise Example" ; Email = "elise@sample.com" }
                    WorkerBee { Id = 12 ; Name = "Testy McTesterson" ; Email = "Testy@Test.com" }
                ])
            ]
        }    
    }

Sample4.doc
```

![BasicHtml5](https://github.com/user-attachments/assets/714e0e98-46c1-4736-979a-63600671d06c)

### Adding Base64 Encoded Images

`ScratchImage` offers methods for loading images from files, byte arrays, streams, or embedded resources.  Images added in this way have the image bytes encoded into the html, so that if an HTML file is exported from the notebook, it can be shared without sending any additional image files.

```FSharp
module Sample5 =
    open ChickenScratch.HtmlExpressions

    let doc = div {
        ScratchImage.FromResource typeof<ScratchImage>.Assembly "ChickenScratch.Resources.ChickenScratch.png"
    }

printfn "%A" Sample5.doc

Sample5.doc
```

![BasicHtml6](https://github.com/user-attachments/assets/e7155ce0-e15c-4bc4-826c-912551fd9741)

Images of type .jpg, .png, and .gif are supported.

A `Prototype` element can be provided to a `ScratchImage`, and all attributes of that prototype will be added to the image.  If the prototype includes a `_class` attribute, that class will be added to the image rather than replacing the unique class that is generated for it.

If the image is going to be used multiple times, it can be split into a style and instances, so that the encoded bytes aren't repeated.

```FSharp
module Sample6 =
    open ChickenScratch.HtmlExpressions

    let myImage = 
        "ChickenScratch.Resources.ChickenScratch.png"
        |> ScratchImage.FromResource typeof<ScratchImage>.Assembly 
        |> ScratchImage.WithPrototype (img { _style "border: solid 3px green" })

    let doc = div {
        myImage.Style

        ul {
            li { myImage.Instance }
            li { myImage.WithPrototype( img { _width "64px" } ).Instance }
            li { myImage.WithPrototype( img { _width "32px" } ).Instance }
        }
    }

printfn "%A" Sample6.doc

Sample6.doc
```

![BasicHtml7](https://github.com/user-attachments/assets/f36c4601-b6af-428f-8cf1-8253e82b7258)

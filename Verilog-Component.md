
## Introduction

The creation of Custom Components written in Verilog is a much different process than the one followed for other ISSIE components. The code is designed in a way such that it can be used for other purposes in the future as well, with very few alterations (e.g. an Assembly language to RAM contents editor and compiler).

The creation of the Verilog Component was separated into 5 parts. The most challenging parts and potential improvements will be analyzed for each part. The 5 parts are:


- [Code Editor](#code-editor)
- [Grammar and Parser](#grammar-and-parser)
- [F# representation of the AST](#f#-representation-of-the-ast)
- [Semantic Error Checking and UI](#semantic-error-checking-and-ui)
- [AST -> CanvasState](#ast-->-canvasstate)


## Code Editor

The first step was setting up a code editor. In order to follow the creation procedure of other components, a `Verilog` category was added in the Catalogue, with elements:
- `New Verilog Component`
- List of already created Verilog components  

When the user clicks on `New Verilog Component`, a `Verilog Popup` appears which has the code editor inside. Above the code editor, the component name input field is located, which in this case is set to `Disabled` and equal to the Verilog module name specified by the user. 

The Code Editor used is [react-simple-code-editor](https://github.com/satya164/react-simple-code-editor), a simple editor which provides only syntax highlighting. In order to bind it with F#, Fable provides some react Helpers and specifically the `Fable.React.Helpers.ofImport` function which allows the instantiation of imported React components, and is used as follows:

```fsharp
let inline codeEditor 
  (props : CodeEditorProps list)
  (elems : ReactElement list)
    : ReactElement =
      ofImport "default" "react-simple-code-editor" (keyValueList CaseRules.LowerFirst props) elems

```

The props need to be defined as an F# Type, matching the names and characteristics of the React element props. 

```fsharp
type CodeEditorProps = 
    | Placeholder of string
    | Value of string
    | OnValueChange of (string -> unit)
    | Highlight of (string -> obj)
    | TabSize of int
    | InsertSpaces of bool
    | IgnoreTabKey of bool
    | Padding of int
    | TextAreaId of string
    | TextAreaClassName of string
    | PreClassName of string
```

So now, by using the `codeEditor` function we can create a code editor react element (similar to creating a `div [] []`). In ISSIE, it is used as follows:

```fsharp
codeEditor 
  [
    CodeEditorProps.Placeholder ("Start Writing your Verilog Code here..."); 
    CodeEditorProps.Value ((sprintf "%s" this.state.code)); 
    OnValueChange (fun txt -> 
        (this.setState (fun s p -> {s with code=txt}))
        props.Dispatch <| SetPopupDialogCode (Some txt)
        props.Compile {props.DialogData with VerilogCode=Some txt}
    )             
    Highlight (fun code -> Prism.highlight(code,language));
  ]
  []
```

### Syntax Highlighting

`react-simple-code-editor` suggests the use of `PrismJS` for Syntax Highlighting, which supports multiple languages, including Verilog. Setting up PrismJS in F# is easy and really simplifies the highlighting task because of the pre-existing Verilog Grammar-tokenizer-highlighter: 

```fsharp
type PrismCore =
    abstract highlight : string * obj -> string

[<ImportAll("../VerilogComponent/prism.js")>]
let Prism: PrismCore = jsNative

[<Emit("Prism.languages.verilog")>]
let language : obj = jsNative
```

### React Stateful Component  

A problem that arises by using the code editor is that `OnValueChange` (i.e. whenever the user changes the code) the whole editor is re-rendered. This means that the cursor is moved to the end of the code. Of course, this is undesirable behavior, because the user cannot properly type his code. 




## Grammar and Parser

## F# representation of the AST

## Semantic Error Checking and UI

## AST -> CanvasState

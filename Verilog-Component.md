## Introduction

The creation of Custom Components written in Verilog is a much different process than the one followed for other ISSIE components. The code is designed in a way such that it can be used for other purposes in the future as well, with very few alterations (e.g. an Assembly language to RAM contents editor and compiler).

The creation of the Verilog Component was separated into 5 parts. The most challenging parts and potential improvements will be analyzed for each part. The 5 parts are:


- [Code Editor](#code-editor)
- [Grammar and Parser](#grammar-and-parser)
- [F# representation of the AST](#f-representation-of-the-ast)
- [Semantic Error Checking and UI](#semantic-error-checking-and-ui)
- [AST -> CanvasState](#ast---canvasstate)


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

To solve the aforementioned problem, the code editor is wrapped inside a react stateful component, which has the ability to keep track of its state (cursor position), giving the expected outcome of a normal code editor whenever it is re-rendered.

```fsharp
type CERSCProps =
    { CurrentCode : string
      ReplaceCode : string Option
      Dispatch : (Msg -> unit)
      DialogData: PopupDialogData
      Compile: (PopupDialogData -> Unit)}
type CERSCState = { code: string; }

type CodeEditorReactStatefulComponent (props) =
    inherit Component<CERSCProps, CERSCState> (props)
    
    do base.setInitState({ code = "module NAME();\n  // Write your IO Port Declarations here\n  \n  \n  \n  // Write your Assignments here\n  \n  \n  \nendmodule" })

    override this.componentDidUpdate (prevProps,prevState) =
        match (props.ReplaceCode <> None && prevProps.ReplaceCode = None) with
        |true -> 
            this.setState(fun s _-> {s with code = Option.get props.ReplaceCode} )
            props.Dispatch <| SetPopupDialogCode (props.ReplaceCode)
            props.Compile {props.DialogData with VerilogCode=props.ReplaceCode}
        |false -> ()

    override this.render () =
            codeEditor [
                    CodeEditorProps.Placeholder ("Start Writing your Verilog Code here..."); 
                    CodeEditorProps.Value ((sprintf "%s" this.state.code)); 
                    OnValueChange (fun txt -> 
                        (this.setState (fun s p -> {s with code=txt}))
                        props.Dispatch <| SetPopupDialogCode (Some txt)
                        props.Compile {props.DialogData with VerilogCode=Some txt}
                    )             
                    Highlight (fun code -> Prism.highlight(code,language));]
                    []
```

## Grammar and Parser

Once the code is complete, it needs to be represented in a format that F# understands. This is done by parsing the input string to generate the Abstract Syntax Tree (AST). The parsing is done using the `NearleyJS` parser which turns the input string into a JSON object.

NearleyJS is very easy to use as the user only needs to specify the grammar rules for his input. The process is as follows:
- Write grammar rules in a `.ne` file
  - Example:
    ```javascript
    MODULE_ITEM
    -> INPUT_DECL _ {%function(d,l, reject) {return {Type: "item", ItemType: "input_decl", IODecl: d[0], ParamDecl: null, Statement: null, Location: l};} %}
    | OUTPUT_DECL _ {%function(d,l, reject) {return {Type: "item", ItemType: "output_decl", IODecl: d[0], ParamDecl: null, Statement: null, Location: l};} %}
    | PARAMETER_DECL _ {%function(d,l, reject) {return {Type: "item", ItemType: "parameter_decl", IODecl: null, ParamDecl: d[0], Statement: null, Location: l};} %}
    | STATEMENT _ {%function(d,l, reject) {return {Type: "item", ItemType: "statement", IODecl: null, ParamDecl: null, Statement: d[0], Location: l};} %}
    ```
  - For full grammar see [verilogGrammar.js](https://github.com/tomcl/issie/tree/master/src/Renderer/VerilogComponent/VerilogGrammar.js)
- Compile the `.ne` file to a `.js` file using the Nearley Compiler
- Parse the string using the `parse` function provided by Nearley specifying the grammar rules `.js` file
- The `parse` function returns a `JSON object` as defined in the `.ne` file


## F# representation of the AST

After parsing the code, we have a JSON object (JSON = JavaScript Object Notation). However, in order to use the JSON in F#, we need to transform it into an F# record. Before that, the record needs to be defined explicitly.

Following the format of the JSON-AST produced by Nearley, the result is of `type VerilogInput` where:

```fsharp
type IdentifierT = {Name: string; Location: int}

type ModuleNameT = {Type : string; Name : IdentifierT}

type NumberT = {Type: string; NumberType: string; Bits: string option; Base: string option; UnsignedNumber: string option; AllNumber: string option; Location: int }

type RangeT = {Type: string; Start: string; End: string; Location: int}

type IOItemT = {Type: string; DeclarationType: string; Range : RangeT option; Variables: IdentifierT array}

type ParameterT = {Type: string; Identifier: IdentifierT; RHS: NumberT}
type ParameterItemT = {Type: string; DeclarationType: string; Parameter : ParameterT;}

type PrimaryT = {Type: string; PrimaryType: string; BitsStart: string option; BitsEnd: string option; Primary: IdentifierT}

type ExpressionT = {Type: string; Operator: string option; Head: ExpressionT option; Tail: ExpressionT option; Unary: UnaryT option}
    and UnaryT = {Type: string; Primary: PrimaryT option; Number: NumberT option; Expression: ExpressionT option}

type AssignmentLHST = {Type: string; PrimaryType: string; BitsStart: string option; BitsEnd: string option; Primary: IdentifierT}    
type AssignmentT = {Type: string; LHS: AssignmentLHST; RHS: ExpressionT}

type StatementItemT = {Type: string; StatementType: string; Assignment : AssignmentT;}

type ItemT = {Type: string; ItemType: string; IODecl: IOItemT option; ParamDecl: ParameterItemT option; Statement: StatementItemT option; Location: int}

type ModuleItemsT = {Type : string; ItemList : ItemT array}

type ModuleT = {Type : string; ModuleName : IdentifierT; PortList : string array; Locations: string array; ModuleItems : ModuleItemsT}

type VerilogInput = { Type:string; Module: ModuleT; }
```

For the conversion from JSON to F# Record, the library `Fable.SimpleJson` provided by `Fable` will be used. `Fable.SimpleJson` can automatically parse a JSON object to an F# Record (given that the record matches the JSON object keys). In other words, with a single line of code (see below) the original Verilog Code in now in a format F# can understand and manipulate. 
```fsharp
let parsedAST = nearleyResult |> Json.parseAs<VerilogInput>
```


## Semantic Error Checking and UI

PENDING

## AST -> CanvasState

PENDING
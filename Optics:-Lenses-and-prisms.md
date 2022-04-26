Historically Issie did not use deeply nested record types so there was little motivation to use lenses. As it got more complex the need for a better way to do nested record update properly became apparent, and this has now been implemented with an optics library `Common/Optics` taken with small modifications from `https://github.com/xyncro/aether`.

For an (easy) read that motivates Optics see [this blog post](https://medium.com/@heytherewill/functional-programming-optics-in-net-7e1998bfb47e). There are many other more precise descriptions.

Currently minimal use is made of Optics, see `Symbol.selectSymbols` for an example of this - using standard naming `name_` is the name of a lens to access record field `Name`. The `Lens` definitions are in `DrawModeType` - after the relevant record types.

Expect much more use in the future.

The following introduction is an expanded Tutorial on basic Lens use and some notes on Issie conventions which should be followed.

## Issie's Introduction to Optics

Optics are an alternative (functional) way to access and update fields of records. F# has built-in update syntax which breaks down when updating nested records. Optics are about the same as F# built-in for single-level field access, and work better for deeply nested fields.

The key to using optics properly is to make the **Lenses** that combine field get and (immutable) update functions with 100% standard names (derived from the field names).

Here is an example:

```fsharp
open Optics // top-level modules containing Optics library. Should be opened whenever lenses are used.


type Appearance = {
   Color: Color
   Opacity: float
}

let color_ = Lens.create (fun a -> a.Color) (fun c a -> {a with Color = c}
let opacity = Lens.create (fun a -> a.Opacity) (fun o a -> { a with Opacity = o}

type Thing = {
   Appearance: Appearance
   Pos: float
}

let appearance_ = Lens.create (fun t -> t.Appearance) (fun a t -> {t with Appearance = a}
let pos_ = Lens.create (fun t -> t.Pos) (fun p t -> { t with Pos = t}
```

There are three operations on fields of a record we can now do the standard F# way, or using optics:


```fsharp
open Optics
let thing: Thing = ...
let newPos = 2.4
let changeP (pos:float) = pos + 1.

// getting the value of a field
let thingPos = Thing.Pos // standard way
let pos = Optic.get pos_ thing // using Optics

// setting the value of a field
let thing' = {thing with Pos = newPos} // standard way
let thing' = Optic.set pos_ newPos thing // using Optics

// mapping a function over  a field 
let thing' = {thing with Pos = changeP thing.Pos} // standard way
let thing' = Optic.map pos_ changeP thing // using Optics
```

From which we see that for single field access Optics are slightly simpler for `map`, about the same for `update`, and more noisy for `get`.

The *noise* coming from the Optic functions can be reduced by using operators:

```fsharp
open Optics
open Operators // for the operators
Optic.get = ^.
Optic.set = ^=
Optic.map = ^%

// getting the value of a field
let pos =  pos_ ^. thing // using Optics

// setting the value of a field
let thing' = (pos_ ^= newPos) thing // using Optics

// mapping a function over  a field 

let thing' = (pos_ ^% changeP) thing // using Optics
```

If Optics are used everywhere and all maintainers trained this is possibly a good idea, the operators 
are easy to remember. Against this, for those not familiar with them, they are completely opaque.

Alternatively, the `Optic` submodule can be opened:

```fsharp
open Optics
open Optic // for get,set,map without qualifier

// getting the value of a field
let pos =  get pos_ thing // using Optics

// setting the value of a field
let thing' = set pos_ newPos thing // using Optics

// mapping a function over  a field 

let thing' = map pos_ changeP thing // using Optics
```

My preference is **not** to use the operators, and to open `Optic` if appropriate.

### Why use Optics?

Optics start to make a lot of sense when operations on nested records are needed, or when operations are pipelined:

```fsharp
open Optics
open Operators // for >->

let thing' = 
   thingGenerator()
   |> (fun thing -> 
        {thing with Appearance = {thing.Appearance with Color = changeC thing.Appearance.Color}}) // standard way

let thing' = 
   thingGenerator()
   |> Optic.map (appearance_ >-> color_) changeC
```

This example is the one Optics work best for , `get` and `set` are not so unpleasant done the standard way, but still less noisy using Optics when in a pipeline as here.

### Standard Optics names

The names of lenses are normally defined right after the type definition they refer to. See `DrawModelType.fs` for examples.

* Lens for field `MyField`: `myField_`
* Lens for subfield `FieldB` of field `FieldA`: 
* `fieldB_fieldA_` is equivalent to `(fieldA_ >-> fieldB_)`

In draw block the `Symbol` and `BusWire` `Model` fields are accessed by field names from any block (different accessors in each case).

Thus the lens to access `Symbols` field of `SymbolT.Model` from the current module `Model` record is defined as 

* `symbols_` (in Symbol)
* `wire >-> symbols` (in BusWire)
* `(wire_ >-> symbol_ >-> symbols_)` (in Sheet)

This is a very special case where there is no ambiguity.

### Advanced Optics

* Having mastered lenses for field access, note that lenses for looking up elements in Maps are also available. See `DrawModelType` for examples.
* Note also prisms - which access fields of record type options. Don't confuse this with fields which are option types in records: Lenses work fine for that!

#### Conventions in Issie. 

We define specific *can in theory fail* `Map` lookup lenses for access to individual values of the Model maps which are accessed via ID keys and therefore *should never fail*. In this case we still use a `failwithf` to explicitly tag a failure with a `"What?..."` error message - but expect this to be impossible to happen. See the example of `symbolOf_` in `DrawModelType`. We use, as a convention, a singular version of the map name followed by suffix `Of` to indicate `Map` lookup.

* `field_` Lens to access field `Field`.
* `fieldA_fieldB_` Two-level lens. Same as `(fieldA >-> fieldB)`. Maybe this is never worth defining?
* `thingOf_ tId` Lens to access map element. Accesses element `tId` of field `Things` (which must be a `Map`).
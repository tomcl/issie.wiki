Historically Issie did not use deeply nested record types so there was little motivation to use lenses. As it got more complex the need for a better way to do nested record update properly became apparent, and this has now been implemented with an optics library `Common/Optics` taken with small modifications from `https://github.com/xyncro/aether`.

For an (easy) read that motivates Optics see [this blog post](https://medium.com/@heytherewill/functional-programming-optics-in-net-7e1998bfb47e). There are many other more precise descriptions.

Currently minimal use is made of Optics, see `Symbol.selectSymbols` for an example of this - using standard naming `name_` is the name of a lens to access record field `Name`. The `Lens` definitions are in `DrawModeType` - after the relevant record types.

Expect much more use in the future.
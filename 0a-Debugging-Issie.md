Issie is written as pure functional code (nearly always) with the idea that most code should be correct by construction and need no debugging. This is of course not true. The resources for debugging Issie are as follows:

* Run Issie with `npm run dev` or `npm run debug`. The `debug` script sets `ASSERTS` on in the code. This slows down simulation by a factor (100?). ASSERTS were used in the original Issie but not much since then, so they are of limited use.
* When running Issie as above press `Ctrl/Shift/i` to open the *dev tools window*. Normally you look at the console tab of this, which shows all `printf` output from the running app.
* When part of the app crashes (white window, or something obviously wrong) the exception will be shown in the dev tools console as a red test backtrace. often there are multiple exceptions - always look at the first (highest in window) one.
* To debug an exception:
    * Look at the error message.
    * Go down the red text looking for the *top `.fs` file reference*. (The `.js` file above this will be unhelpful library code).
    * You can click the reference to go to the relevant F# code in dev tools, and then look up the F# file and line number in your IDE.
    * Exceptions in F# **should not happen**. When they do in Issie, they are because of unsafe code that has failed, e.g. `Option.get` on `None`, `Map.find` with a none-existent key, array index out of bounds, an incomplete match statement (these should never exist), of a `failwithf` code  generated exception with an error message. You can work out why the code failed and fix it.
* To debug Elmish messages:
    * Switch on  `trace all` on from the Issie files menu.
    * The dev tools console will show Elmish messages (type `Msg`) in the order they are executed. You can see what each message does by finding the reference to the message value in `update.fs`. Since all Issie state change comes from messages the history of the app can be understood in this way.
* Further debugging:
   * Add print statements to the code `printf "%A"  x` will print any type x. `printf "%dA" x` will print d characters of a large structure x (the default print size is quite small). NB - if you add debug messages please delete them after debugging is complete, or make them proper messages switched on according to debug level. Unfortunately in Issie we do not have consistent use for logging, so debugging prints tend to be ad hoc. It is useful to add to all your debug messages a searchable key so you can easily find them and delete them.
   * Improve an existing `failwithf` message by adding data to print.
   * Use in F# debugger, set breakpoints, etc. I do not do this. Is it ever worth it?
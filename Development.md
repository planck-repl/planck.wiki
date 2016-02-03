Planck is half Objective-C and half ClojureScript.

The simplest (but slowest) way to develop is to make a change to the source, and then do `script/build`, and test your changes by running `build/Release/planck`.

For changes to the ClojureScript, one faster way to develop Planck is to develop using Planck itself. You can run `build/Release/planck` and, within Planck, revise function definitions for the namespaces it uses. It is not currently possible to dynamically load the Planck namespaces (via, for example, `(require 'planck.repl :reload)` after having specified `-c planck-cljs/src`), but you can redefine individual functions if you use `in-ns` to go into a namespace and then copy revisions to functions directly into the REPL.

For changes to the Objective-C, you can `open planck.xcodeproj` and if you launch the project, the REPL will be live in the output window. The output window doesn't support the terminal control needed for VT100 sequences, so it is put into "dumb terminal" mode. Developing this way lets you set breakpoints on Objective-C code.


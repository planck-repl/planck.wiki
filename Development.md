## Code Changes

Planck is half Objective-C and half ClojureScript.

The simplest (but slowest) way to develop is to make a change to the source, and then do `script/build`, and test your changes by running `build/Release/planck`.

For changes to the ClojureScript, one faster way to develop Planck is to develop using Planck itself. You can run `build/Release/planck` and, within Planck, revise function definitions for the namespaces it uses. It is not currently possible to dynamically load the Planck namespaces (via, for example, `(require 'planck.repl :reload)` after having specified `-c planck-cljs/src`), but you can redefine individual functions if you use `in-ns` to go into a namespace and then copy revisions to functions directly into the REPL.

For changes to the Objective-C, you can `open planck.xcodeproj` and if you launch the project, the REPL will be live in the output window. The output window doesn't support the terminal control needed for VT100 sequences, so it is put into "dumb terminal" mode. Developing this way lets you set breakpoints on Objective-C code.

## Tests

Planck has unit tests (using `cljs.test`) that can be run relatively quickly via `script/test`. You can update tests and reload test namespaces dynamically.

Planck's integration tests (which involve running the built Planck binary) can be run via `script/test-int`. A lot of the integration tests are in a very simple shell script `int-test/script/gen-actual` which produces output. Once the output is what you'd like, you can run `script/certify` to copy the expected output into the code tree. These tests are getting a bit slow as they start up the Planck binary over and over again, so creating tests as unit tests is preferable when possible.

Planck can run the ClojureScript compiler's `cljs.core` namespace tests (`cljs.core-test`) by using `script/test-core`.

Planck's entire set of tests is executed via `script/test-all`. (This is done in CircleCI.)



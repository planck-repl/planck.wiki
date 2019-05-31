# Vision

_Hybrid ClojureScript Native Libraries_

A new ability to author and consume "hybrid" ClojureScript libraries which include native code is introduced, further extending ClojureScript's reach and utility.

Facilities and conventions are introduced, allowing library authors to bind ClojureScript library code to native code embedded in the same library. Multi-architecture support exists, and native code can make use of external native shared libraries and / or host dependencies.

Low-overhead FFI marshaling mechanisms are employed, intentionally catering to high-performance use cases.

Library consumers make use of hybrid libraries using the same mechanisms used to consume regular pure ClojureScript libraries.

# Strategy

- Explore and implement this vision using Planck / JavaScriptCore, binding ClojureScript to embedded C library code, using Planck's notion of classpath, `io/resource` infrastructure, _etc._

- Don't attempt to provide a completely general FFI mechanism with an ability to call arbitrary native C libraries. (This can be a very complex endeavor, and is a non-goal for this project.) Instead provide pragmatic and useful infrastructure covering common, yet simple calling patterns, allowing library authors bind ClojureScript to the embedded C libraries (while hiding any complex considerations within libraries themselves).

- In addition to passing primitives, support passing structs encoded into typed arrays with facilities to arrange for proper host alignment on the ClojureScript / JavaScript side. The idea is that the raw pointer can be used with a "reinterpret" cast in C. The same thing can be done for return values. 
  - Perhaps build tooling that facilitates creating proper alignment from C struct source. (See [[Using Shared Structs]].)

- Define sufficiently clear specification and mechanisms so that library authors can independently create hybrid libraries. At the same time, don't be overly prescriptive, thus allowing for innovation in library creation space.

- Lean towards trying to keep specs / mechanisms not Planck-specific and not JavaScriptCore-specific where possible (especially with the names used), with the idea that there could conceivably be other implementations (Replete macOS, others), but break this notion where needed to make progress.

# Prior Art

- Native Clojure deps: https://github.com/swannodette/native-deps
- Shared Structs: https://github.com/mafintosh/shared-structs
- Planck FFI experimental branch: https://github.com/planck-repl/planck/tree/ffi


# Open Questions

- Is the bulk of the Planck implementation in a Planck-bundled namespace that depends on Planck primitives? This approach seems to be ideal in that it makes it much easier to debug things or compose different approaches. (For example, things work out great using the primitives that are in the experimental `ffi` branch, composed with things like using `io/resource`.) We'd need a primitive to produce things like what `uname -p|m|i|o` give.

- Assuming embedded native shared object code is simply "on the classpath", it seems that standard OS mechanisms can be used to load that code if on disk, but what if it is embedded as a resource in a JAR. Do we simply copy it out to disk and then load.
  - Experiment has shown that things work great with `io/resource` if the `*.so` is on disk (as a result of GitDeps). Planck is also now getting a native ability to create temporary directories, so perhaps an `io/copy` could be used to put the native dep in a temp dir.

- Provide an ability to initialize the embedded native code. Do we pass in a global JavaScripCore context reference during init? This allows the native library to augment the JavaScript runtime with globals, _etc_.

- If embedded native code wants to link to external shared code, does this essentially mean that `LD_LIBRARY_PATH` or somesuch needs to be set up by user prior to launching Planck?

- Do we support a non-standard extension to `deps.cljs` (where instead of `:foreign-libs` we craft up something like `:native-libs`). If we don't, perhaps `native_deps.cljs` that mimics the structure, or if we do, perhaps put the stuff under a namespaced key for now, like `:x-planck/native-libs`.

- The pattern used by Clojure native deps went with something like `linux/x86_64`, but one problem with this is that sometimes a binary depends on the distro (usually, glibc). This is why we have bespoke binaries here https://planck-repl.org/binaries/

- Do we just look for `JSValueGetType(ctx, args[0]) == kJSTypeObject` and somehow detect that an argument is a typed array and then get the `void*` bytes pointer and pass it into the native call. (This is perhaps how we could marshal structs, by simply assuming that all typed arrays are meant to be passed in in this fashion? This might paint us into a corner if we wanted to have an argument be, say an array of integers.)
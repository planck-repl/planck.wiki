# What?

This is an experiment supporting a core idea that underpins [[Hybrid ClojureScript Native Libraries]].

With C code like:

```c
struct aStruct {
    int32_t i;
    char buf[1024];
    char someChar;
    int someInt;
};

...

struct aStruct *foo = JSObjectGetTypedArrayBytesPtr(ctx, obj, exception);
fprintf(stderr, "foo->i: %d\nfoo->buf[0]: %c\nfoo->buf[1]: %c\nfoo->someChar: %c\nfoo->someInt: %d\n",
        foo->i, foo->buf[0], foo->buf[1], foo->someChar, foo->someInt);
```

Calling it from Planck:

```
liquid-xtal.core=> (let [struct (.aStruct structs)]
              #_=>   (set! (.-i struct) 42)
              #_=>   (aset (.-buf struct) 0 (.charCodeAt \A 0))
              #_=>   (aset (.-buf struct) 1 (.charCodeAt \B 0))
              #_=>   (set! (.-someChar struct) (.charCodeAt \C 0))
              #_=>   (set! (.-someInt struct) 87)
              #_=>   (js/PLANCK_TEST_SHARED_STRUCTS (.-rawBuffer struct)))
foo->i: 42
foo->buf[0]: A
foo->buf[1]: B
foo->someChar: C
foo->someInt: 87
nil
```

# How?

First, build Planck using this branch: https://github.com/planck-repl/planck/tree/shared-structs

This simply adds a new `js/PLANCK_TEST_SHARED_STRUCTS` primitive that does a reinterpret cast on the bytes in a passed array buffer to the test struct, and prints out its values.

Then use the [shared structs](https://github.com/mafintosh/shared-structs) library to drive it. To make this easy, it is set up as a Webpack-based foreign lib in the `liquid-xtal` project in this branch: https://github.com/planck-repl/liquid-xtal/tree/shared-structs-foreign-lib

If the built version of the `planck` binary is on your path, via

```
export PATH=/Users/mfikes/Projects/planck/planck-c/build:$PATH
```

then with this `deps.edn`

```clojure
{:deps {github-planck-repl/liquid-xtal
        {:git/url "https://github.com/planck-repl/liquid-xtal"
         :sha "8ef3fc82c805cab22d60b5210d8535aee43a7949"}}}
```

you can just fire up `plk` and support for Git deps and foreign libs will set up everything and you can then just `(require 'liquid-xtal.core)` and it will exercise the code path above.

# TODO

While the above shows using typed arrays to pass a struct, more needs to be done to achieve the overall vision:

- Create a Clojure-oriented way of specifying structs (as opposed to C source strings). Perhaps data-driven, so that the base struct specification is edn. 
  - It might also be interesting to explore `s/cat` as a way to specify structs, generating edn from it.
  - It would be interesting to have a C struct parser that can generate the edn.
- Perhaps create a Clojure-oriented way of instantiating structs and interacting with them. (Is it feasible to build something that ends up feeling like working with `deftype`?)
- Build FFI mechanism into Planck so that from JavaScript, you can call a function with a mixture of primitive and struct arguments, with Planck performing the typed byte array array pointer casts for those arguments that are not primitives.
  - This FFI mechanism is arguably independent of the typed array encoding mechanism. (Library authors could conceivably just use the shared structs library as was done above to effect that encoding.)
- Build shared object loading code into Planck so that it can load shared object code embedded in a library (essentially loading it from "classpath")
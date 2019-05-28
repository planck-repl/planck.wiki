# What?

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

you can just fire up `plk` and Planck's support for Git deps, and foreign libs will set up everything and you can then just `(require 'liquid-xtal.core)` and it will exercise the code path above.


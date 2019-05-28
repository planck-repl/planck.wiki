TL;DR:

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
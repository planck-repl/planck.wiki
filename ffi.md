Check out the `ffi` branch.

`script/clean`

`script/build --fast`

Make `native.c` somewhere on your filesystem:

```c
#include <math.h>

double funky(double x) {
    return sinh(1.0 / tgamma(x));
}
```

Compile it to a `.so`:

```bash
cc -fPIC -shared -o libnative.so native.c
```

Calling into this `.so` (note the full path to the `.so` is passed below):

```
$ planck-c/build/planck
ClojureScript 1.10.520
cljs.user=> (def libnative (js/PLANCK_DLOPEN "/Users/mfikes/Desktop/libnative.so"))
#'cljs.user/libnative
cljs.user=> (def funky-sym (js/PLANCK_DLSYM libnative "funky"))
#'cljs.user/funky
cljs.user=> (js/PLANCK_NATIVE_CALL funky-sym 3 #js [3] #js [3.2])
0.42434936931066086
```

Above, `3` is `FFI_TYPE_DOUBLE`, and the arguments to `js/PLANCK_NATIVE_CALL` are essentially saying that `funky` is a function that returns a double, takes a single argument of type double, (essentially telling Planck's native code how to marshal the call when using `libffi`), and we are making the call passing a double parameter `3.2`.

Messing around generating a more idiomatic ClojureScript function using the `js/PLANCK_*` primitives:

```
cljs.user=> (defn make-fn [sym ret-type arg-types]
       #_=>   (fn [& args]
       #_=>     (js/PLANCK_NATIVE_CALL sym ret-type arg-types (into-array args))))
#'cljs.user/make-fn
cljs.user=> (def funky (make-fn funky-sym 3 #js [3]))
#'cljs.user/funky
cljs.user=> (funky 3.2)
0.42434936931066086
```


Closing the library when done:

```
cljs.user=> (js/PLANCK_DLCLOSE libnative)
nil
```

All of the marshaling code is in [ffi.c](https://github.com/planck-repl/planck/blob/ffi/planck-c/ffi.c). But if you look at the current code, you can see that it is really limited to working with a single double input and single double output. Parts of the conditional marshaling code are in place, but are not driven completely by the arguments to `js/PLANCK_NATIVE_CALL`.
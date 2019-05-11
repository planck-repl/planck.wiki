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
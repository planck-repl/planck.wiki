Check out the `ffi` branch.

`script/clean`

`script/build --fast`

Make `native.c`

```c
#include <math.h>

double funky(double x) {
	return sinh(1.0 / tgamma(x));
}
```
# Simplest Use

You will need 4 things:

* Include: `#include <Hourglass.h>`
* Initialize: `Hourglass hourglass`
* Sync: `hourglass.sync();`
* And show: `hourglass.println();`

you could check the included `01_Bare.ino` example:

```{c++}
  /* Create one hourglass in the simplest usage */
  #include <Hourglass.h>

  /* Hourglass object*/
  Hourglass hourglass;

  void setup() {
    Serial.begin(115200);
  }

  void loop() {
    /* Syncronize the hourglass */
    hourglass.sync();

    /* Print ellapsed time in seconds */
    hourglass.println();

    /* do something ... */
    delay(1000);
  }
```

The method `println()` is one of the extra tools of this library. If you want to get the value, use:

```{c++}
  double value = hourglass.elapsed();  // returns, by default, time in seconds as double;
```

`elapsed()` method has an optional argument to select the unit output, in minutes, hours or days;

## String name

A hourglass can be named. Some methods optionally use this.

```{c++}
  hourglass.name = "clock";
```

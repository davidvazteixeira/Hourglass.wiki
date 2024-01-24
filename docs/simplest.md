# Simplest Use

You will need 3 steps:

1. Include: `#include <Hourglass.h>`
1. Initialize: `Hourglass hourglass;`
1. Sync: `hourglass.sync();`

Then, you can use other hourglass methods to show or get your elapsed time.

Check the included example `01_Bare.ino`:

```c++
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

```c++
  double value = hourglass.elapsed();  // returns, by default, time in seconds as double;
```

`elapsed()` method has an optional argument to select the unit output, in minutes, hours or days;

## String name

A hourglass can be named. Some methods optionally use this.

```c++
  hourglass.name = "clock";
```

[Here you can find all the instance methods.](https://github.com/davidvazteixeira/Hourglass/wiki/methods/hourglass)
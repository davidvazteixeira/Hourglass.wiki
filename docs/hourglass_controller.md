# HourglassController

## Use case

The primary use of this controller is to centralize all the hourglasses.

## Include

To use the controller, you must include another file:

```c++
  #include <HourglassController.h>
```

HourglassController depends on Hourglass and will include that for you, so it's useless to explicitly include both.

The above include will instanciate an object for you for easy use:

```c++
  HourglassController Hourglasses;
```

## Simplest case

If the project needs 4 hourglasses:

```c++
  Hourglasses.create(4);  // Creates 4 hourglasses
```

The above method is almost equivalent to:

```c++
  Hourglass h1;
  Hourglass h2;
  Hourglass h3;
  Hourglass h4;

  // Or just inline:
  // Hourglass h1, h2, h3, h4;
```

However, the HourglassController instance 'Hourglasses` has many tools to manage your hourglasses!

> Note: Only hourglasses created with `create` method will be seen by the controller.

To simplify the doc, the next sections assumes that you call Hourglasses.create(N), with N at least 1 (default);

## Instance Name

Didn't like the HourglassController instance name?

Include the "Base" alternative and instanciate yourself:

```c++
  #include <HourglassControllerBase.h>

  HourglassController hgc;
```

Now you can use like:

```c++
  hgc.sync();
```
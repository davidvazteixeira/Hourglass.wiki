# HourglassTools

To use the tools, you must include another file:

```c++
  #include <HourglassTools.h>
```

HourglassTools depends on Hourglass and will include that for you, so it's useless to explicitly include both.

The above include will instanciate an object for you for easy use:

```c++
  HourglassTools::Serial HourglassSerial;
```

## Instance Name

Didn't like the HourglassTools instance name?

Include the "Base" alternative and instanciate yourself:

```c++
  #include <HourglassToolsBase.h>

  HourglassTools::Serial hgts;
```

Now you can use like:

```c++
  hgts.reset(Hourglasses);
```
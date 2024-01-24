# HourglassTools

Optional tools for use with Hourglass, separated in namespaces.

To use the tools, you must include another file:

```c++
  #include <HourglassTools.h>
```

The above include will instanciate an object for you for easy use:

```c++
  HourglassTools::Serial HourglassSerial;
```

## Instance Name

Didn't like the HourglassTools instance name?

Include the "Base" alternative and instanciate yourself:

```c++
  #include <HourglassToolsBase.h>

  HourglassTools::Serial hgt;
```

Now you can use like:

```c++
  hgt.reset(Hourglasses);
```
### HourglassTools::Serial

Optional tools for use with Hourglass, separated in namspaces.

### Serial

A debug tool to use with HourglassController.

It asks for an id (or 'a' for all) to reset a hourglass.Just call inside serialEvent method.

```{c++}
  void serialEvent() {
    /* Send a number (id) or 'a' (all) to reset the hourglass */
    HourglassSerial.reset(Hourglasses);
  }
```

Note: Safe. It checks for bounds. If `id` value do not exists, a friendly error message in Serial will be shown.

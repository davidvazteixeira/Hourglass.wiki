# HourglassTools::Serial Methods

## void reset(HourglassController &controller)

A tool to use in serialEvent or inside a test with Serial.availble.

```c++
  HourglassSerial.reset(Hourglasses);
```

The argument is a HourglassController instance.

> Note: Safe. It checks for bounds. If `id` value do not exists, a friendly error message in Serial will be shown.

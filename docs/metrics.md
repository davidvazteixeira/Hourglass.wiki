# Metrics

## Size

The ESP32 "Blink.ino" compiled is:

```
  Sketch uses 237061 bytes (18%) of program storage space. Maximum is 1310720 bytes.
  Global variables use 21048 bytes (6%) of dynamic memory, leaving 306632 bytes for local variables. Maximum is 327680 bytes.
```

Using `Serial.begin()` and `Serial.prinln()` is

```
  Sketch uses 262217 bytes (20%) of program storage space. Maximum is 1310720 bytes.
  Global variables use 21344 bytes (6%) of dynamic memory, leaving 306336 bytes for local variables. Maximum is 327680 bytes.
```

Now, with merged with `01_Bare.ino`, is:
```
  bBSketch uses 262957 bytes (20%) of program storage space. Maximum is 1310720 bytes.
  Global variables use 21384 bytes (6%) of dynamic memory, leaving 306296 bytes for local variables. Maximum is 327680 bytes.
```

It's +740 bytes in flash and and +40 bytes in dynamic memory.
### HourglassController: void create(short num = 1)

Creates a hourglass (default is 1). Each hourglass has an ID.

```{c++}
  Hourglasses.create(4); // Create four in a row
  // IDS: 0, 1, 2 and 3
```

> Note: It's a dynamic creation! Take care with memory.

### HourglassController: void remove(short id)

Remove from memory the hourglass

```{c++}
  Hourglasses.remove(2); // removes the 3rd hourglass. Count starts from zero.
```

> Note: IDs are the position of the hourglass in a list. Removing will update the IDs.

### HourglassController: void setName(short id, String name)

Set the name of a hourglass;

```{c++}
  Hourglasses.serName(0, "clock1");
  Hourglasses.serName(1, "clock2");
```

### HourglassController: void sync()

Sync all hourglasses in a row.

```{c++}
  Hourglasses.sync();
```

It's the same as, without the controller:

```{c++}
  Hourglass h1;
  Hourglass h2;
  Hourglass h3;
  Hourglass h4;

  void loop() {
    h1.sync();
    h2.sync();
    h3.sync();
    h4.sync();
  }
```

### HourglassController: double elapsed(short id)

Get the elapsed time of a hourglass.

```{c++}
  double value = Hourglasses.elapsed(0); // get the first hourglass seconds
```

### HourglassController: void reset(short id, double value = 0.0)

Reset time by id. Default is zero.

```{c++}
  Hourglasses.reset(0, 10);   // reset hourglass 0 to 10 seconds
```

### HourglassController: void reset(String name, double value = 0.0)

Reset time by name. Default is zero.

```{c++}
  Hourglasses.reset("clock1", 10); // reset hourglass "clock1" to 10 seconds
```

### HourglassController: void reset_all(double value = 0.0)

Set all hourglasses to some value. Default is zero

```{c++}
  Hourglasses.reset_all(10); // reset hourglasses 10 seconds
```

### HourglassController: void print(short id, char unit = 's')

print by id.

```{c++}
  Hourglasses.print(0);
```

### HourglassController: void println(short id, char unit = 's')

Just call print with a newline. Check print method.

### HourglassController: void print(String name, char unit = 's')

print by name.

```{c++}
  Hourglasses.print("clock1");
```

### HourglassController: void println(String name, char unit = 's')

Just call print with a newline. Check print method.

### HourglassController: void print_all(char line = 'C')

print all hourglasses in columns (default) or in rows.

call print method for each hourglass.

```{c++}
  Hourglasses.print_all('R');
  // just print one on each line

  Hourglasses.print_all('C');
  // all in one line, separated with spaced pipes: " | "
```

### HourglassController: void summary()

Create a summary of all hourglasses. It's like print_all with names.

```{c++}
  Hourglasses.summary();
```

### HourglassController: short count()

Get the number of hourglasses.

```{c++}
  short count = Hourglasses.count();
```


### HourglassController: short find(String name)

Find the hourglass if by name

```{c++}
  short id = Hourglasses.find("clock1");
```

A better use is with dynamic names in String object.

### HourglassController: void setOutput(Stream &stream)

Set the output of the print-like functions.

```{c++}
  Hourglasses.setOutput(Serial2); // Set output to another Serial
```

> Note: create method use this. The new created hourglass will not be updated.

```{c++}
  Hourglasses.setOutput(Serial2);
  Hourglasses.create(4);  // 4 hourglasses with Serial2 as output
```

```{c++}
  Hourglasses.create(4);  // 4 hourglasses with Serial as output
  Hourglasses.setOutput(Serial2);
  // hourglass print-like will output to Serial 2
  // but all houtglasses print-like will still output to Serial
```
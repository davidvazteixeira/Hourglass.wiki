## Hourglass methods

### void sync()

The most important method of the lib. It syncs the time using the Arduino STD lib micros().

```{c++}
  hourglass.sync();
```

Call this just before any other methods or, in fast loops, just at the beginning.

### double elapsed(char unit)

Get the elapsed time. Default is seconds.

```{c++}
  double seconds = hourglass.elapsed(); // or hourglass.elapsed('s');
  double minutes = hourglass.elapsed('m');
  double hours = hourglass.elapsed('h');
  double days = hourglass.elapsed('d');
```

### void reset(double value = 0.0, char unit = 's')

Reset (or set) the time. Default is zero.

```{c++}
  hourglass.reset();   // zero
  hourglass.reset(1);   // set to 1 second
  hourglass.reset(1, 's');   // set to 1 second
  hourglass.reset(1, 'm');   // set to 60 seconds (1 minute)
  hourglass.reset(1, 'h');   // set to 3600 seconds (1 hour)
  hourglass.reset(1, 'd');   // set to 86400 seconds (1 day)
```

For a total customization, just do a time calculation using the defined macros:

```{c++}
  hourglass.reset(1*DAY + 2*HOUR + 30*MINUTE + 10*SECOND);

  // SECOND is just equal 1, so you can ommit
  hourglass.reset(1*DAY + 2*HOUR + 30*MINUTE + 10);
```

### void setOutput(Stream &stream)

The default stream to be used in the print like methods. The default stream is Serial. Don't need to call this method in this case.

```{c++}
  String my_output;
  hourglass.setOutput(my_output);
```

Now, any print-like method will use my_output string and not Serial.

### void print(char unit = 's')

Tool to print the values with unit to stream.

```{c++}
  hourglass.print(); // print time in seconds with "s" unit
  hourglass.print('m'); // print time in minutes with "m" unit
  hourglass.print('h'); // print time in minutes with "h" unit
  hourglass.print('d'); // print time in minutes with "d" unit
```

print method has a special auto unit that selects the best representative unit for the value:

```{c++}
  hourglass.print('a'); // select the best unit based on the value.
```

### void println(char unit = 's')

Just call print with a newline. See print method.


### void timestamp()

Print the value in a timestamp format.

```{c++}
  hourglass.timstamp();
```

* Example 1:
    * Value 93784 seconds is equal 1 day, 2 hours, 3 minutes and 4 seconds. The timestamp will output "1d2h3m4s"
* Example 2:
    * Value 86584 seconds is equal  1 day, **0 hours**, 3 minutes and 4 seconds. The timestamp will output "1d3m4s"

### void timestampln()

Just call timestamp with a newline. See timestamp method.

### void info(char unit = 's')

Info method prints the name with time. Or just the time when hourglass do not has a name.

```{c++}
  hourglass.info();
```

The info method use the print method, so `unit' argument is the same. Without name, it's equal the print method.

Example: With a named hourglass "clock", the output should be:

```
  clock: 10s
```

### void infoln(char unit = 's')

Just call info with a newline. See info method.
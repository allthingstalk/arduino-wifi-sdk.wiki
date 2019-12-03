# Debug

The library outputs useful information such as your WiFi details, AllThingsTalk connection details, connection status details and errors, messages going in/out, raw messages and much, much more.

> When choosing a baud rate, if your board supports it, you should go for 115200 or higher, because higher speed baud rates mean less time wasted (by the CPU) outputting messages, therefore not halting your code.

## Enable Debug Output

Output of this information is not enabled by default. To enable it, you need to pass the name of your Serial interface to `debugPort()`  
For example, if you have `Serial.begin(115200)` in your `setup()` function, you'd add `debugPort(Serial)`:

```cpp
void setup() {
  Serial.begin(115200);
  device.debugPort(Serial);  // Now the library knows where to output debug information
  device.init();
}
```

That’s it! You should now see debug information from the library along with your serial output (if you have some).

> When enabling Debug Output, make sure to define it before anything else from this library, so you can see all output from the library.

## Enable Verbose Debug Output

By enabling the debug as shown above, you’re getting normal debug output level.  
If you wish to enable verbose debug output (which outputs a lot more useful information about behind-the-scene operations) you can do that by adding a `true` argument to the existing `debugPort(Serial)` method.


> Enabling verbose debug output instead of normal debug output can help you significantly when troubleshooting your code.

**Example:**

```cpp
void setup() {
  Serial.begin(115200);
  device.debugPort(Serial, true);
  device.init();
}
```
The [Teensy](https://www.pjrc.com/teensy/) is a (to quote their linked site):
> complete USB-based microcontroller development system

that is a better, beefier, and smaller alternative to many Arduinos and their derivatives.

We use the Teensy 3.2 for data acquisition. The gist is to use the `IntervalTimer` library, in conjunction with the special Teensy `ADC` library (essentially [this example](https://github.com/pedvide/ADC/blob/master/examples/analogReadIntervalTimer/analogReadIntervalTimer.ino)), to do precise sampling of our assorted analog signals. A number of code samples are available in the [sketches](https://github.com/aforren1/teensy-sensors/tree/master/sketches) folder.
# Leds

You must plug your leds like this: (Example using GPIO 25, Shorter leg plugged onto the blue wire)
![Button Schemantics](https://github.com/Com-Ericmas001/Rpi/raw/master/Doc/Images/Led.png)

Code examples making leds blink : (Example using GPIO 25 for led)
```
        /// <summary>
        /// This led will blink every 1 seconds
        /// </summary>
        private async Task LedBlinkAsync(IGpioController controller)
        {
            var led = new Led(controller, GpioEnum.Gpio25);
            while (true)
            {
                led.TurnOn();
                await Task.Delay(1000);
                led.TurnOff();
                await Task.Delay(1000);
            }
        }

        /// <summary>
        /// This toggle led will blink every 1 seconds
        /// </summary>
        private async Task ToggleLedBlinkAsync(IGpioController controller)
        {
            var led = new ToggleLed(controller, GpioEnum.Gpio25);
            while (true)
            {
                led.Do();
                await Task.Delay(1000);
            }
        }
```
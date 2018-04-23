# Buttons

You must plug your buttons like this: (Example using GPIO 25)
![Button Schemantics](https://github.com/Com-Ericmas001/Rpi/raw/master/Doc/Images/Button.png)

Code examples writing in the console : (Example using GPIO 25 for button)
```
        private class ConsoleOnOffListener : IOnOffListener
        {
            public void TurnOn(object activator)
            {
                Console.WriteLine("The button has been activated");
            }

            public void TurnOff(object activator)
            {
                Console.WriteLine("The button has been deactivated");
            }
        }

        /// <summary>
        /// This button will be activated as long as it is pressed
        /// </summary>
        private void ListenToButton(IGpioController controller)
        {
            var button = new Button(controller, GpioEnum.Gpio25, "Simple Button").AttachListener(new ConsoleOnOffListener());
            Task tskButton = button.RunAsync();
            Task.WaitAll(tskButton);
        }

        /// <summary>
        /// This button will be activated and then deactivated and then activated and so on, each time it has been pressed.
        /// </summary>
        /// <remarks>
        /// Long press will toggle multiple times
        /// </remarks>
        private void ListenToToggleButton(IGpioController controller)
        {
            var button = new ToggleButton(controller, GpioEnum.Gpio25, "Toggle Button").AttachListener(new ConsoleOnOffListener());
            Task tskButton = button.RunAsync();
            Task.WaitAll(tskButton);
        }
```

Code examples using button to control a Led : (Example using GPIO 25 for button and GPIO 16 for the led)
```
        /// <summary>
        /// This button will turn on a Led as long as it is pressed
        /// </summary>
        private void LedWithButton(IGpioController controller)
        {
            var button = new Button(controller, GpioEnum.Gpio25, "Simple Button Simple Led").AttachListener(new Led(controller, GpioEnum.Gpio16));
            Task tskButton = button.RunAsync();
            Task.WaitAll(tskButton);
        }

        /// <summary>
        /// This button will turn the led on and off and on and off..., each time it has been pressed 
        /// </summary>
        /// <remarks>
        /// Long press will toggle multiple times
        /// </remarks>
        private void LedWithToggleButton(IGpioController controller)
        {
            var button = new ToggleButton(controller, GpioEnum.Gpio25, "Toggle Button Simple Led").AttachListener(new Led(controller, GpioEnum.Gpio16));
            Task tskButton = button.RunAsync();
            Task.WaitAll(tskButton);
        }

        /// <summary>
        /// This button will turn the led on and off and on and off..., each time it has been pressed 
        /// </summary>
        /// <remarks>
        /// Long press will be only one toggle.
        /// </remarks>
        private void ToggleLedWithButton(IGpioController controller)
        {
            var button = new Button(controller, GpioEnum.Gpio25, "Simple Button Toggle Led").AttachListener((IOnPressListener) new ToggleLed(controller, GpioEnum.Gpio16));
            Task tskButton = button.RunAsync();
            Task.WaitAll(tskButton);
        }
```
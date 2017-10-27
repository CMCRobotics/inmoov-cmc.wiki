The main controlling board is a [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi) with a [Adafruit 16-Channel PWM/Servo HAT for Raspberry Pi](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/).

The hat uses an IC [PCA9685: 16-channel, 12-bit PWM Fm+ I²C-bus LED controller](https://www.nxp.com/products/interfaces/ic-bus/ic-led-controllers/16-channel-12-bit-pwm-fm-plus-ic-bus-led-controller:PCA9685) ([datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)).

For configuring this chip, we use a Python library [Adafruit Python PCA9685](https://github.com/adafruit/Adafruit_Python_PCA9685).
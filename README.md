# SH1107-MicroPython-Library
MicroPython library for SH1107 display

Provided code is initializing display on SCL pin 5 and SDA pin 4 using I2C. Resolution of display is 128x128 pixels, and we will rotate content on the screen by 90 degrees.
```
from machine import Pin, I2C
import sh1107

i2c0 = I2C(0, scl=Pin(5), sda=Pin(4), freq=400000)
display = sh1107.SH1107_I2C(128, 128, i2c0, address=0x3d, rotate=90)
display.sleep(False)
display.fill(0)
display.text('SH1107', 0, 0, 1)
display.text('driver', 0, 8, 1)
display.show()
```

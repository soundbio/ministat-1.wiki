Small dosing pumps

## Rotation sensor

A reflective optical sensor such as [Fairchild QRD1114](https://www.fairchildsemi.com/datasheets/QR/QRD1114.pdf) can detect the rollers as they go by. Drill a 1/4" dia hole in the pump housing, open up the corners slightly with a rat-tail file, and the QRD1114 slides in nicely.

[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/pump_sensor.jpg | height = 300px ]]
[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/pump_sensor_hole.jpg | height = 300px ]]

### PSoC4 pump control

8-Feb-2015 [[ https://github.com/hivebio/ministat-1/commit/9f615c914e01c0bad94bef64b01e68ae9707245a ]]

### Raspberry Pi pump control

Testing 8-Dec-2015 with python code [cpump.py](https://github.com/hivebio/ministat-1/blob/master/raspberry-pi-2/SensorTest/cpump.py)

[[ https://github.com/hivebio/ministat-1/raw/master/Docs/Images/RPiPumpInterface-1.png ]]
[[ https://github.com/hivebio/ministat-1/raw/master/Docs/Images/steps.png | height = 240px ]]

### Components

Tested components

 item | mfr P/N  |   |  |
 --- | --- |--- | ---
Reflective photosensor | Fairchild QRD1114 | [Mouser 512-QRD1114](http://www.mouser.com/ProductDetail/Fairchild-Semiconductor/QRD1114/?qs=%252bB4HepoMqkBZ8%2F997UtAOw%3D%3D) | $1.49 ea 
Quad darlington driver | ST Micro ULN2068B | [Mouser 511-ULN2068B](http://www.mouser.com/ProductDetail/STMicroelectronics/ULN2068B/?qs=FOlmdCx%252bAA1wPaLyx9Xj0g%3D%3D) | $2.69 ea 
Peristaltic pump | [[PeristalticEbay]] |  | $11.00 ea
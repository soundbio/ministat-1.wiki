## Temperature control and monitoring

Temperature must be accurately controlled in order to obtain reproducible growth conditions.

It would be a feature to be able to operate different culture cells at different temperatures in parallel (e.g. for temperature-tolerance evolution experiments).

### Accuracy
What accuracy is needed? 
* Absolute accuracy
* Stability throughout experiment
* Consistency from tube to tube of a multi-culture array

Estimating 0.5C absolute, 0.2C stability/consistency is adequate.

Whatever approach is implemented, we should characterize its accuracy under varying ambient conditions and with different stirring/agitation conditions. Ideas for what can we use as a calibration reference:
* Calibrated glass thermometer, water bath
* Distilled water ice/water bath for 0C reference
* Platinum RTD as linear sensor for interpolation

### Direct test tube heating/cooling

We will place an electric resistance heater on the test tube and implement feedback temperature control using a thermistor temperature sensor. Ideally sensor measures the culture itself using a thermowell; alternatively the outside of the testube can be measured. 

Proposed sensor is [Murata NXFT15XH103FA2B050](http://www.mouser.com/ProductDetail/Murata-Electronics/NXFT15XH103FA2B050/?qs=MY6wChARw2zAaOVWXBjKxw%3D%3D) 1.2mm dia thermistor, 10Kohm @ 25C, $0.90 from Mouser Electronics. This fits inside a 2mm OD stainless steel tube as thermowell. (TBD: how to seal off end of thermowell.)
[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/tubing_thermistor.jpg | height=300px]]

This spreadsheet shows the thermistor voltage response when using a 10k series resistor to the 1.024V internal reference of the microcontroller. Considering ADC resolution is 0.5mV/count, this is capable of resolving 0.1C over a reasonable range. [[ https://github.com/hivebio/ministat-1/blob/master/Docs/ThermistorResponseNXFT.xlsx ]]

Heating element could be a power resistor. In this picture a precision Caddock 15W resistor has been mounted to a copper collar made from a short section of plumbing pipe. Resistor is ~$3 from [Mouser](http://www.mouser.com/ProductDetail/Caddock/MP915-250-1/?qs=%2fha2pyFadug1D0IHX3u9%252bqMmB9zZenoVLs21DHTt9bcpu9c%2fO1DK7Q%3d%3d), could probably find something cheaper.
[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/heat_collar.jpg | height=300px]]


### Alternatives

#### Incubator

The entire experiment can be placed inside an incubator.

#### Water bath

The test tubes could be partially submerged in a stabilized water bath. This might be more compact than an incubator.


## Temperature control and monitoring

Temperature must be accurately controlled in order to obtain reproducible growth conditions.

It would be a feature to be able to operate different culture cells at different temperatures in parallel (e.g. for temperature-tolerance evolution experiments).

### Accuracy
What accuracy is needed? 
* Absolute accuracy
* Stability throughout experiment
* Consistency from tube to tube of a multi-culture array

Estimating 0.5C absolute, 0.2C stability/consistency is adequate.

Whatever approach is implemented, we should characterize its accuracy under varying ambient conditions. Ideas for what can we use as a calibration reference:
* Calibrated glass thermometer, water bath
* Distilled water ice/water bath for 0C reference
* Platinum RTD as transfer reference

### Direct test tube heating/cooling

We will place an electric resistance heater on the test tube and implement feedback temperature control using a thermistor temperature sensor. Ideally sensor measures the culture itself using a thermowell.

Proposed sensor is [Murata NXFT15XH103FA2B050](http://www.mouser.com/ProductDetail/Murata-Electronics/NXFT15XH103FA2B050/?qs=MY6wChARw2zAaOVWXBjKxw%3D%3D) 1.2mm dia thermistor, 10Kohm @ 25C.




### Alternatives

#### Incubator

The entire experiment can be placed inside an incubator.

#### Water bath

The test tubes could be partially submerged in a stabilized water bath. This might be more compact than an incubator.

#### Direct test tube heating/cooling

We could place an electric heating coil surrounding the test tube and implement feedback temperature control using a temperature sensor. Ideally sensor is immersed in the culture itself.

Advantage would be the ability to operate different culture cells at different temperatures in parallel (e.g. for temperature-tolerance evolution experiments).

If operation below room temperature is required, a thermoelectric cooler would be appropriate.

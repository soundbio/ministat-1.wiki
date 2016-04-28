## Temperature control and monitoring

Temperature must be accurately controlled in order to obtain reproducible growth conditions.

It would be a feature to be able to operate different culture cells at different temperatures in parallel (e.g. for temperature-tolerance evolution experiments).

### Accuracy
What accuracy is needed? 
* Absolute accuracy
* Stability throughout experiment
* Consistency from tube to tube of a multi-culture array

Estimating 0.5C absolute, 0.2C stability/consistency is adequate.

Whatever approach is implemented, we should characterize its accuracy under varying ambient conditions and with different stirring/agitation conditions.

### Calibration 10-May-2015
This effort established calibration points for the Murata thermistor, in situ, as reported by the microcontroller, by comparison to a trusted reference sensor.
#### RTD calibration check
We used a platinum RTD [Heraeus 32207704](http://www.mouser.com/ProductDetail/Heraeus-Sensor-Technology/32207704/?qs=MQgg6%252bVqoaPzD8bze3g5zw%3D%3D) as reference temperature sensor. These are rated as "F 0.3" accuracy, which is ±(0.3 + 0.005 |t|) C relative to a theoretical linear 3850ppm/K response. We did a "kitchen verification" of 0C (ice bath) and 100C (boiling point); the measurements, 1000.7ohms@0C and 1387.5ohms@100C, were within the manufacturer's spec. [Caveats: (1) tap water, not distilled water, was used; (2) boiling temperature was not corrected for altitude/barometric pressure.] The RTD was mounted in a 5/32" OD brass tube, with some heatsink grease to assist heat transfer.

[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/RTD_Kitchen_Cal.jpg | height=200px]]
#### Thermistor calibration
The thermistor and reference RTD, in their respective metal tubes, were inserted in the culture chamber tube, which contained about 45 ml of tap water. The water was heated from 24C ambient to 50C, with several pauses. During the pauses, when the temperature rate-of-change was small, corresponding measurements were made between thermistor ADC readings (reported via ROS) and RTD resistance (measured with a handheld multimeter).

[[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/Thermistor_and_RTD.jpg | height=300px]]  [[ https://github.com/hivebio/ministat-1/blob/master/Docs/Images/Thermistor_Cal_Points.png | height=300px]]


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

### Components

#### Tested components

 item | mfr P/N  |   |  |
 --- | --- |--- | ---
 Thermistor, 1.2mm dia, 10Kohm @ 25C |  Murata NXFT15XH103FA2B050 | [Mouser](http://www.mouser.com/ProductDetail/Murata-Electronics/NXFT15XH103FA2B050/?qs=MY6wChARw2zAaOVWXBjKxw%3D%3D) | $0.90 ea @ 1pc
 Stainless steel tubing, 2mm dia (14 ga)| Small Parts h0083010t316who | [Amazon B000FN1R4K](http://www.amazon.com/Stainless-Steel-Hypodermic-Tubing-Length/dp/B000FN1R4K) | $10 (3ft length)
Platinum RTD, 1Kohm@0C | Heraeus 32207704 | [Mouser](http://www.mouser.com/ProductDetail/Heraeus-Sensor-Technology/32207704/?qs=MQgg6%252bVqoaPzD8bze3g5zw%3D%3D) | $3.09ea @ 1pc
 Power Resistor, 25ohm 15W, TO-220 | Caddock MP915-250-1 | [Mouser](http://www.mouser.com/ProductDetail/Caddock/MP915-250-1/?qs=%2fha2pyFadug1D0IHX3u9%252bqMmB9zZenoVLs21DHTt9bcpu9c%2fO1DK7Q%3d%3d) | $3.24 ea @ 1pc
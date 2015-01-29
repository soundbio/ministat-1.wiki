## Cypress PSoC4 Microcontroller

"System on a Chip" with configurable analog and digital logic, in addition to ARM Cortex-M0 processor.

Using http://www.cypress.com/?rID=92146 $4 prototyping kit to start.
[[http://www.cypress.com/fckimages/myresources/CY8CKit-049_sm(1).jpg]]

PSoC configuration as of [25-Jan-2015](https://github.com/hivebio/ministat-1/commit/f45420f6ede51c96521f735c038aa995f1dc399b)
[[https://github.com/hivebio/ministat-1/blob/master/Docs/Images/ministat1_snap.png]]

### Cypress Bridge Control Panel

This free application provided by Cypress gives a basic real-time plotting interface ("strip chart") for values sent out by the microcontroller over its serial port. Here is a plot of photodiode signal (arbitrary units), as a drop of milk is stirred into a testube:

[[https://github.com/hivebio/ministat-1/blob/master/Docs/Images/bridge_control_plot.png]]

Variables are defined in a dialog:

[[https://github.com/hivebio/ministat-1/blob/master/Docs/Images/bridge_control_vars.png]]

The data format is defined with an "RX8 command string", e.g.:
`RX8 [ H = 52 ] @0photo @1photo @2photo @3photo X @0pump @1pump @2pump @3pump X @0volt @1volt @2volt @3volt X @0corr @1corr @2corr @3corr X @0count @1count` that must correspond with the print statements in the firmware.
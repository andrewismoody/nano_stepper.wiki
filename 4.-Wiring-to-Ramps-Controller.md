The next step is to wire the NZS to your controller, it will be assumed that your controller uses Step Sticks (green modules shown below) like the Ramps controller one shown below.

![Ramps Board](http://misfittech.net/product_images/uploaded_images/b52543cabe8fa1cf98e1860433d07429.png)

With the NZS you will no longer need the step stick for your motor as the NZS has built in driver. On the axis you are putting the NZS on remove the step stick from the controller and then wire the power, ground, step and direction to the NZS. The wiring for the step sticks is shown below.

![Wiring Schematic](http://misfittech.net/product_images/uploaded_images/00b2bacaa3cdd7df94dba302164cad94.png)

So to replace the step stick with the NZS you would wire the NZS pins to pins on the RAMPs board as shown below.

![Pinout](http://misfittech.net/product_images/uploaded_images/ea95dc253defdbdc7b4a24e8fb391a33.png)

The VIN, GND, STP, and DIR should be connected to the pins on the NZS with the same names. The above diagram shows the connection for the X axis on the RAMPS only, the other axis have similar wiring.

The RAMPS boards have 5V logic levels, hence the VIN pin should be connected to the 5V VIN pin on the RAMPS board. Other boards like Smoothie which uses 3.3V logic will have slightly different wiring.

Note if you have the firmware set up for the ERROR pin on the NZS to be an ENABLE then you would include the enable wire as shown below, again the ENABLE would be connected to the ERROR pin on the NZS. If you are not sure which way your firmware is configured, do not connect the enable pin.

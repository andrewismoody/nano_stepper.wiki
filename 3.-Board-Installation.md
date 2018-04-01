This is a guide to installing the Smart Stepper a.k.a. Nano Zero Stepper (NZS) on your stepper motor.

## Attach Magnet
The NZS feedback loop is done by measuring the rotation of the magnet included with your NZS. This magnet needs to be connected to the shaft on the stepper motor. This is done by using epoxy or super glue. The magnet will be glued to the back of the stepper motor on the shaft, it is recommended for the maximum accuracy that a nylon washer be glued between the stepper motor and magnet.

The nylon washer between the motor shaft and the magnet reduces the magnetic loss through the motor shaft, thus increasing the magnetic field for the encoder to read. The magnet shipped with the NZS is a “strong” magnet and will work without using the nylon washer between motor and magnet but the increased magnetic field with nylon washer is better for encoder.

Care should be taken to try and center the magnet on the shaft.

![Magnet Placement](http://misfittech.net/product_images/uploaded_images/8e2b6bcc0f8f959b5a39c99a70adaa8c.png)

The glue should be allowed to dry before proceeding to attach PCB board.

## Attach PCB
The next step is to remove the four screws on back of the stepper motor in prep for installing the PCB board. Then using the screws and nylon washers included with the NZS attach the PCB to back of the motor leaving a small gap between the top of the magnet and the sensor IC chip as shown below.

![Attach Board](http://misfittech.net/product_images/uploaded_images/1b3f38a38fa233421d44b864ce7d72c1.png)

Please note that different stepper motors might require different length screws for attaching the NZS to motor. The kit comes with 40mm long screws but if you need a different length screw please contact us and we will try and get you the right length screws for you motor.

The PCB design layout should have clearance for the screw head, however we recommended that the nylon washer be placed on the top side of the PCB as shown below.

![Screw Head Clearance](http://misfittech.net/product_images/uploaded_images/2419b00498f00372b91e447e12a24f75.png)

## Connect Power
The blue screw terminals is for the Motor Power connections this power is normally 12V or 24V and should not exceed 40V. The positive terminal for the power connection is closest to the mounting screw, the negative is closest to the capacitor can. Please note that wiring the polarity of the motor power in reverse will fry the board.

## Connect Motor
The NZS is designed for dual phase motors, ie stepper motors with 4 wires. The four wires on the stepper motor are connected internally to two sets of coils as shown below:

![Motor Coils](http://misfittech.net/product_images/uploaded_images/96058d250a42fdeddd496f9f4f7f7aaa.png)

The easy way to determine which wires are which is by using an ohm meter, if there is resistance between two wires then the two wires are connected to the A or the B coil. The wiring to the NZS should be done as shown below.

![Coil Wiring](http://misfittech.net/product_images/uploaded_images/fb932f9c8ef8db4a6e101eece8c2c77f.png)

It does not matter which coil (A or B) is wired to the top two terminals on the NZS or which direction the coils are wired as the firmware will detect this and correct for reverse motor wiring.

The NZS includes some crimp terminals and connectors for wiring up your stepper motor if you choose to use them.

![Crimping](http://misfittech.net/product_images/uploaded_images/9abe4665151a614528857e97412417b1.png)

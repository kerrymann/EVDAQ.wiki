Welcome to the DAQ wiki!

This will be used to test the motor, prop, controllers, batteries, and DAQ all before it goes on the airplane.  And then also be used for a on aircraft DAQ.

I am going to use a VESC which will output a bunch of data (motor eRPM, batt voltage, Batt current, Motor current, MOSFET temp and throttle setting) via USB (or UART).  I need to take that data into the Ardunio that will separately be recording the thrust and airspeed and write it into a .csv on a SD card.

For the thrust I bought a  20KG Beam Load Cell and a HX711 AD.  I also want to read thermocouples that I will embed into the motor to record motor temperature.


https://www.amazon.com/gp/product/B01DLHKMO2
https://www.amazon.com/gp/product/B075B68PML
https://www.amazon.com/gp/product/B01H5FNA4K


Sample rated will be limited given the arduino.  We will see how noisy the data ends up being.  All of my testing will be for getting steady state values.  I can buffer the signal inputs and/or average over 10s of seconds of need be.


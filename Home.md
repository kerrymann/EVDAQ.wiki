Welcome to the EVDAQ wiki!

![](https://github.com/kerrymann/EVDAQ/blob/master/2018-12-10.png?raw=true)

This will be used to test the motor, prop, controllers, batteries, and DAQ all before it goes on the airplane.  And then also be used for a on aircraft DAQ.  More information on the electric aircraft project can be found on youtube: https://www.youtube.com/watch?v=RC9Mnnvgnm4&list=PLetB73wnbGV9vNUd5BXBl-IPHgAv1bC4J

I am going to use a VESC which will output a bunch of data that I need to take into the Ardunio and combined with the recording of the thrust and airspeed.  The time stamped data (~1/sec) will be written into a .csv on a SD card for later analysis.

For the thrust I bought a  20KG Beam Load Cell and a HX711 AD.  I also want to read thermocouples that I will embed into the motor to record motor temperature.

The wishlist of data in order of priority:

1. Thrust
1. Airspeed
1. Motor eRPM
1. Throttle setting
1. Battery voltage
1. Motor current
1. Motor temperature
1. MOSFET temp
1. Battery current


Sample rated will be limited given the arduino.  We will see how noisy the data ends up being.  All of my testing will be for getting steady state values.  I can buffer the signal inputs and/or average over 10s of seconds of need be.

This code will not be anything ground breaking.  Mostly taking other portions of already established projects for this application.

# Thrust

***
The thrust data will be measured with a load cell such as the [20kg beam load cell and HX711 ADC from Amazon](https://www.amazon.com/gp/product/B075B68PML).

Some other thrust projects:
* https://github.com/iforce2d/thrustTester

# Airspeed
***
For speed I will be using GPS and possible an anemometer but that will require setup and calibration.  If I can I will run both.  The GPS will give ground speed so wind will have to be accounted for.

https://www.amazon.com/gp/product/B01H5FNA4K


# Motor data
***
The motor controller will be assumed to be a VESC from Benjamin Vedder's project:
https://github.com/vedderb/bldc

But future versions might support a Odrive:
https://github.com/madcowswe/ODrive

The data from the VESC will be:

* Motor eRPM
* Battery voltage
* Battery current
* Motor current
* MOSFET temp
* Throttle setting

Here is some code on getting the data from the VESC:

https://github.com/vedderb/bldc-logger

https://github.com/RollingGecko/VescUartControl

https://github.com/SolidGeek/VescUart

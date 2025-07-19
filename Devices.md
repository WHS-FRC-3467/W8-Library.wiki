# Devices
This section details our W8-Library implementation for devices commonly used in FRC. Subsystems should create instances of these devices, located in the `devices` folder of the library. The `lib\io` folder contains the classes that are responsible for the IO-layering of the devices. We have a file for each product that falls under a particular device category, say `DistanceSensorIOLaserCan.java` in the `distancesensor` folder, and the classes within such files implement the io class for the device, in this case `DistanceSensorIO`. There is also a simulation class for each device category, which is to be passed into the Servo device, instead of the class for the physical device when the robot is in Simulation mode.

## Distance sensor

## Beam Break sensor

## Lights/LEDs

### CTRE CANdle
Addressable LED strips to be controlled by CANdle device, leveraging Phoenix 6 control requests.

### Animations
* EmptyAnimation
* FireAnimation
* LarsonAnimation
* RainbowAnimation
* RgbFadeAnimation
* SingleFadeAnimation
* SolidColor
* StrobeAnimation
* TwinkleAnimation
* TwinkleOffAnimation

### Simulation

## Servo motor
The `ServoIOPWM` class allows for the creation of an instance of WPILib's Servo class. Because the setAngle() method in WPILib's class only sets the angle accurately for servos with an exactly 180 degree range of motion, the `ServoIOPWM` class has its own `setAngle(double degrees)`, `setAngle(Angle angle)` methods, scaling the goal angle to a scaled position from 0 to 1.0, corresponding to the range of full left to full right, which is then fed into WPILib's Servo's `set()` method.

The `ServoIOPWM` class accepts `minAngle` and `maxAngle`, both `Angle` objects, as parameters, allowing our implementation to prevent servos from being commanded to run to an angle that they cannot reach.
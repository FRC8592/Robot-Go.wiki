# Introduction

APIs may vary depending on the type of motor motor controller being used.  Generally speaking, we try to use only two types of motor controllers:

* The [Talon SRX](https://robotpy.readthedocs.io/projects/ctre/en/stable/ctre/WPI_TalonSRX.html) motor controllers.  These are the black controllers and they can control a variety of motors.
* The [Talon FX](https://robotpy.readthedocs.io/projects/ctre/en/stable/ctre/WPI_TalonFX.html) motor controllers.  These are exclusively built into the Falcon 500 motors.

The links above will take you to the basic documentation for these classes.  The Falcon motor controllers are highly capable and the full set of documentation for these controllers is extensive.

## Installing the motor libraries

The standard WPI installation does not include the CTRE motor controller classes.  You'll need to install these manually.  Follow the steps below to make these controllers available for use in your project.

1. Download and install CTRE libraries: [CTRE Phoenix Libraries](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases)

2. In VS Code, right click on build.gradle and select "Manage Vendor Libraries"

3. Select "Install New Libraries (Offline)"

4. Check the box for the CTRE libraries

## Motor class libraries

For both types of motor controllers, we generally want to import the controlMode class.  This class allows us to select the operating mode of the motor.  Some example modes are PercentOutput, Position and Velocity.  There are several others.

We will also need to import the WPI_TalonSRX or WPI_TalonFX libraries, depending on what type of controllers we are using.

`import com.ctre.phoenix.motorcontrol.ControlMode;`

`import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;   // Include if using Talon SRX controller`

`import com.ctre.phoenix.motorcontrol.can.WPI_TalonFX;    // Include if using Falcon 500 motor`

## Instantiating the motor objects (examples):

`turretRotate = new WPI_TalonSRX(12);                    // Example CAN bus ID is 12`

`turretFlywheel = new WPI_TalonFX(7);                    // Example CAN bus ID is 7`

## Controlling power to the motor

`turretRotate(ControlMode.PercentOutput, 0.55)          // Set turret rotate motor to 55% power`

`turretFlywheel(ControlMode.PercentOutput, -1.0)        // Set flywheel motor to -100% (reverse) power`

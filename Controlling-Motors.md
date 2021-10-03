# Introduction

APIs may vary a bit depending on the motor type.  We use Falcon 500 motors for our chassis, which use the TalonFX motor classes.

import libraries:

`import com.ctre.phoenix.motorcontrol.can.WPI_TalonFX;
import edu.wpi.first.wpilibj.SpeedControllerGroup;`

Instantiate the motor objects:

`rightFront= new WPI_TalonFX(config_hw.rightFrontCAN);`

Control power to the motor:
`rightFront.sset(ControlMode.PercentOutput, rightPower)`

[CTRE Phoenix Libraries](https://github.com/CrossTheRoadElec/Phoenix-Releases/releases)







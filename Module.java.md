# Module.java

Module.java contains all the programming for each of our swerve modules. A module is located on each corner of the robot. Each module contains two motors (turning and driving) and one CANCoder. 

# `public class Module`
The beginning of the class just initializes the variables we will use later on in the file. 

## `public Module(int pDrivePort...)`
This function serves as the constructor and sets the variables initialized earlier to their initial values. 

- `mDriveMotor` - The drive motor used for this module.
- `mTurnMotor` - The turning motor used for this module. 
- `mDriveMotor.setInverted(pDriveReversed)` - Determines if the drive motor used in this module should be inverted (reversed) 
- `mTurnMotor.setInverted(pTurnReversed)` - Determines if the turning motor used in this module should be inverted (reversed)

- `mDriveMotorSim` - Creates a new flywheel simulation for the drive motors with a velocity system containing the `Constants.Mechanical.kVoltSecondPerRadian`, and the `Constants.Mechanical.kVoltSecondsSquaredPerRadian`. It also uses the `Constants.Mechanical.kDriveGearBox`, and the `Constants.Mechanical.kDriveMotorGearRatio`. 
- `mTurnMotorSim` - Creates a new flywheel simulation for the turning motors with a velocity system containing the `Constants.Mechanical.kVoltSecondPerRadian`, and the `Constants.Mechanical.kVoltSecondsSquaredPerRadian`. It also uses the `Constants.Mechanical.kTurnGearBox`, and the `Constants.Mechanical.kTurningMotorGearRatio`. 


Note: The last two variables are created solely for the simulation, which does not work in the current program. If you would like to see our simulation, use [this](https://github.com/Ronin-the-Barbarian/9428CashewChickens-Sim) instead. We create flywheel simulations because there is no perfect swerve simulation out there, so flywheels are the next best thing. I wouldn't fully trust this for creating autonomous pathing over your real robot. 

- `driveDistance` - The distance the robot has driven, initially set to 0.
- `turnDistance` - The distance the robot has turned, initially set to 0.

- `absoluteEncoder` - The absolute encoder used for this module. 
- `absoluteEncoderReversed` - Determines if the absolute encoder is reversed for this module. 
- `absoluteEncoderOffset` - Determines the offset for this absolute encoder.
- `turningPID` - Creates a new PID controller for the turning motor with the kp value set to 0.05, the ki value set to 0, and the kd value set to 0. The PID controller is a feedback system for the RobotController. It takes the current power value for the turning motor, and the desired power value, and calculates the next output value for the controller.
- `turningPID.enableContinuousInput` - Enables continuous input on the turning PId controller between negative PI and positive PI. This minimizes the rotations to 180 degrees. 
- `drivingPID` - Creates a new PID controller for the driving motor with the kp set to 1, the ki set to 1, and the kd set to 1. 
- `currentState` - A new swerve module state consisting of the max angular speed in radians per second, and a new Rotation2D of the current angle in radians. 

## `public double getAbsoluteEncoderRad()`
This function gets the angle of the absolute encoder in radians. 
It does this by taking the value of the supply voltage of the absolute encoder and dividing that by the five volt voltage. This returns the percentage of the rotation. We then take that and multiply that by 2, then by PI, which converts it to radians. Then we minus that angle by the absolute encoder offset, and multiply it by -1 if the absolute encoder is reversed. 
## `public SwerveModulePosition getPosition()`
This function returns all possible data about the current position of the robot as a SwerveModulePosition. It returns the `driveDistance` and the `turnDistance` (as a Rotation2D).
# Module.java

## THIS FILE IS VOLATILE - This file could change at any time, and thus might not be up to date. If you need an explanation, contact us at sgfrobots@gmail.com

Module.java contains all the programming for each of our swerve modules. A module is located on each corner of the robot. Each module contains two motors (turning and driving) and one CANCoder. 

# `public class Module`
The beginning of the class just initializes the variables we will use later on in the file. 

## `public Module(int pDrivePort...)`
This function serves as the constructor and sets the variables initialized earlier to their initial values. 

- `mDriveMotor` - The drive motor used for this module.
- `mTurnMotor` - The turning motor used for this module. 
- `mDriveMotor.setNeutralMode(NeutralModeValue.Brake)` - Configures the robot to fully brake whenever output is neutral or disabled. 









- `absoluteEncoder` - The absolute encoder used for this module. 
- `absoluteEncoderReversed` - Determines if the absolute encoder is reversed for this module. 
- `absoluteEncoderOffset` - Determines the offset for this absolute encoder.
- `turningPID` - Creates a new PID controller for the turning motor with the kp value set to 0.05, the ki value set to 0, and the kd value set to 0. The PID controller is a feedback system for the RobotController. It takes the current power value for the turning motor, and the desired power value, and calculates the next output value for the controller.
- `turningPID.enableContinuousInput` - Enables continuous input on the turning PId controller between negative PI and positive PI. This minimizes the rotations to 180 degrees. 

- `currentSpeeds` - Gets the current speeds of the swerve module. This consists of the xSpeed, ySpeed, and turningSpeed. 

- `PathPlannerLogging.setLogActivePathCallback((poses)...` - Takes the path from PathPlanner and applies it in the code. 
- `field = new Field2d()` - Creates a new field object
- `SmartDashboard.putData("Field,field)` - Puts the field object on the Smart Dashboard, for easy visual reference. 

## `public double getState()`
This function returns all positional data for the robot. All it does is call the `currentSpeeds` variable we set earlier.

## `public SwerveModulePosition getPosition()`
This function returns all possible data about the current position of the robot as a SwerveModulePosition. It returns the `driveDistance` and the `turnDistance` (as a Rotation2D).

## `public void setDesiredState(SwerveModuleState pNewState)` 
This function essentially moves each swerve module on the robot. It will only run if it is not currently actively resetting. It also checks to see if the new speed is below 0.001, and if it is, it stops the module and ends the function.

The function first optimizes the angle, allowing the robot to stop from making unnecessary turns. For example, instead of turning 270 degrees to the left, it will turn 90 degrees to the right, achieving the same position.

Then we set the power to the motors. For the drive motors, we use the new speeds passed into the function, multiplied by the cosine of the turning PID error. We then divide that by the theoretical max speed (M/S) and multiply all that by 3, giving it a speed boost. 

For the turning motors, we use the turningPID calculate function, and the Current and New angles of the robot in radians to calculate a speed. Then, we multiply it by the theoretical max speed, and then again by 2. 

After all those calculations, we set the drive & turn motors to their respective new values. Finally, for telemetry, we put information relating to these modules on the SmartDashboard.

## `public void speedChange()`
This function allows us to change the speed of our robot. Using one of the switches, we can double the speed or half it at our choosing. This is done by a simple if statement.

## `public double getCurrentAngleRad()`
This uses some calculations to get the current angle of our modules in radians, rather than degrees. 

## `public void driveIndividually(double speed, double rotation)`
This allows us to test each module individually, at a set speed and rotation. This is useful for debugging, when one module might be working differently than the rest. 

## `public void resetRotation()`
This function does some calculations to reset all modules back to their 0 position. This rotates all the motors in the same direction, and sets their speeds to 0.

## `public void stop()`
This function simply sets the speed of both types of motors to 0. 

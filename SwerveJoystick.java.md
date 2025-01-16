# SwerveJoystick.java
SwerveJoystick is the command that translates input received by any connected controller and turns it into output for the swerve drivetrain. 

## THIS FILE IS VOLATILE - This file could change at any time, and thus might not be up to date. If you need an explanation, contact us at sgfrobots@gmail.com.
Last edited 1/16/25

# `class SwerveJoystick`
## `public SwerveJoystick`
This function initializes the variables that will be used in the SwerveJoystick function. 
- `mSwerveSubsystem` - The swerve subsystem used during the command.
- `mController` - The active controller used to give inputs to the command.
- `xLimiter` - A Slew Rate Limiter to smooth the Robot's X acceleration.
- `yLimiter` - A Slew Rate Limiter to smooth the Robot's Y acceleration.
- `turningLimiter` - A Slew Rate Limiter to smooth the Robot's turning acceleration.
- `addRequirements` - Prevents the scheduler from using the same subsystem for two commands at the same time. 

## `Public void initialize()`
Called whenever the command is first run. Unused in this command.

## `Public void execute`
Ran repetitively when the command's `run()` method is called. This is the bulk of the entire command. It takes the joystick inputs, applys a deadzone, makes it smoother, calculates the speed in meters per second, and drives the subsystem with the calculated speed.  

### Get Joystick Inputs
Joystick inputs are gathered by setting three variables (`xSpeed`,`ySpeed`, and `turningSpeed`) to the controller's left stick Y port, left stick X port, and the right stick X point, respectively. (ports gathered from `Constants.Controllers`)

Note: The X value and the Y value sent to the swerve subsystem are inverted from the input received from the controller. 

### Apply Deadzone
The deadzone is a small radius on the joystick where input is not registered. Typically used to negate small joystick drift and accidental inputs. 


---


The deadzone is calculated by taking the absolute values of the three speed variables set above, and checking if they are greater than the `Constants.Mechanical.kDeadzone`. If they are, that speed variable stays the same. If they are less, the speed variable is set to zero. 

### Make Driving Smoother
Here we make the driving less jerky by limiting the acceleration of the robot, making it more smooth.

We do this by simply using the function `.calculate` on each of the three speed variables. For instance, to make the X speed smoother, we use `xSpeed = xLimiter.calculate(xSpeed);`

### Translate speed to Meters Per Second
In order to actually drive the swerve subsystem, the speed must be in meters per second. 

We determine this by multiplying each speed variable with `Constants.Mechanical.kTeleDriveMaxSpeedMetersPerSecond`. 

### Drive
Finally, after all calculations, we drive the subsystem using the speed variables. 


This is done by: `mSwerveSubsystem.drive(xSpeed, ySpeed, turningSpeed)`
You can also choose to orientate your robot by the field, or the robot. 


- Field relative means that moving forward will go forward on the field, no matter the direction the robot is facing.
- Robot relative means that the robot will move forward based on it's direction, not based on the field. 


## `public void end(boolean interrupted)`
This function is called once the command is finished in the scheduler. All it does is stops the swerve subsystem modules. 

## `public boolean isFinished`
This function is called to determine if the command has finished running. All it does is return `false`
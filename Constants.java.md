# Constants.java

Constants.java is a file that contains all of our final public (global) variables. Variables like the motor ports, weither a specific motor is inverted, etc is stored here. 

## `class MotorPorts`
This class contains all the ports for the driving and turning encoders, the CanCoder's, and the driving and turning encoders. Motors are marked as FL, BL, FR, and BR in the variables, as to differentiate their location on the robot. It also includes an (unused) gyro port. 

## `class Reversed`
This class states if the driving and turning motors and encoders (and the drive absolute encoder) should be reversed in their movement and measurement. 

## `class Mechanical`
This class contains many variables essential for the calculations of the swerve drivetrain.
- `kWheelRadiusMeters` - Each wheel's radius (in meters)
- `kWheelDiameterMeters` - Each wheel's diameter (in meters)
- `kDriveMotorGearRatio` - Each drive motors Gear Ratio, or how much the speed of the wheel is multiplied compared to the speed of the motor. 
- `kTurningMotorGearRatio` - Each turning motors Gear Ratio, the same as above. 
- `kDriveEncoderRot2Meter` - The calculation determining how much each rotation of the driving wheel will move the robot in terms of meters.  Calculated by taking the drive gear ratio, multiplying it by PI, and multiplying that by the wheel diameter. 
- `kTurningEncoderRot2Rad` - The calculation determining how much each rotation on the wheel will turn the robot in terms of radians. Calculated by taking the turning motor gear ratio, multiplying that by 2, and multiplying that by PI.
- `kDriveEncoderRPM2MeterPerSec` - The calculation converting the rotation per minute on the drive motor, to meters per second. Calculated by taking the `kDriveEncoderRot2Meter` variable and dividing that by 60.
- `kTurningEncoderRPM2RadPerSec` - The calculation converting the rotation per minute on the turning motor, to radians per second. Calculated by taking the `kTurningEncoderRot2Rad` and dividing that by 60. 
- `kDriveEncoderResolution` - The amount of times the driving encoder pulses during one full 360 revolution of the driving motor. 
- `kTurningEncoderResolution` - The amount of times the turning encoder pulses during one full 360 revolution of the turning motor.
- `kWheelCircumfereceMeters` - The calculation determining each wheels circumference in meters. Determined by taking the wheel diameter and multiplying it by PI. 
- `kEncoderCPR` - All encoders counts per revolution.
- `kDistancePerPulse`- The calculation to determine how far the robot can go during each pulse of the encoder. Determined by taking the wheel circumference multiplied by the `kEncoderCPR`.

- `kVoltSecondPerRadian` - How much volts are required per second per radian moved. Note: you must find this value for your robot. SysID tool is a convenient way to find this value.
- `kVoltSecondsSquaredPerRadian` - How much volts are required per second squared per radian. Note: you must find this value for your robot. SysID tool is a convenient way to find this value.

- `kDriveGearBox` - The drive motors type. For instance: `DCMotor.getKrakenX60(1)`
- `kTurnGearBox` - The turning motors type. For instance: `DCMotor.getKrakenX60(1)`
- `kRobotWidth` - The width of the robot in meters.
- `kRobotLength` - The length of the robot in meters

- `kFL/BL/FR/BRDriveAbsoluteEncoderOffsetRad` - Each drive encoder offset in radians. 
- `kModulePositions` - Each swerve module's (the module on each corner of the robot containing the drive motor, drive encoder, and the turning motor) position on the robot. Contained as a `Translation2d`.
- `kDriveKinematics` - Caculates the kinematics for the swerve drivetrain. Uses the `kModulePositions` from above. 
- `kDeadzone` - The radius (out of 1) from the center part of the joystick in which the x and/or y value will get zero'd out. Helps drifting controllers. 
- `kPhysicalMaxSpeedMetersPerSecond` - The physical max speed the robot can go in meters per second.
- `kPhysicalMaxAngularSpeedRadiansPerSecond` - The physical max angular speed the robot can turn in radians per second. 
- `kTeleDriveMaxSpeedMetersPerSecond` - The max speed per second the robot is allowed to go in TeleDrive, in meters per second. It is the physical max speed divided by 4.
- `kTeleDriveMaxAngularSpeedRadiansPerSecond` - The max speed the robot is allowed to turn in TeleDrive, in radians per second. It is the physical max angular speed, divided by 4.
- `kTeleDriveMaxAccelerationUnitsPerSecond` - The max acceleration in unknown units per second the robot is allowed to go. Currently unused. 
- `kTeleDriveMaxAngularAccelerationUnitsPerSecond` The max acceleration in unknown units per second the robot is allowed to turn. Currently unused. 

## `class Controllers`
This class contains variables relating to controllers, including button ports, and assigning what controllers can be used. 

The class is split up into two sections, for the two drone controllers we have. These are `class Normal` and `class Drone`. 

The two classes are virtually the same. For each:
- The first 4 variables assign the ports for the joysicks
- The next 2 assign the variables for the dials (if applicable)
- The next 8 assign the ports for the switches
- The final 2 assign the ports for the buttons
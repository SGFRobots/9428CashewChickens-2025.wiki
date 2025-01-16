 
# Robot.java

Robot.java is a standard file in most FRC robot's code.

It calls all related functions based on the current mode selected (Autonomous, TeleOp, Disabled, and Test)

## **`robotInit()`**

`robotInit()` Runs one time commands from the [robotContainer.java](https://github.com/thucchi-cs/9428CashewChickens/blob/main/src/main/java/frc/robot/RobotContainer.java) file, performing all Button Bindings, and putting the Autonomous Chooser on the Dashboard. Basically general unspecific initialization.

## **`robotPeriodic()`**

`robotPeriodic()` runs the scheduler, which is mainly responsible for handling scheduled commands, and running `periodic` commands from subsystem files. Basically starts general periodic commands.

## **`disabledInit()`**
`disabledInit()` is called each time the robot enters Disabled mode. It calls initialization variables for the Disabled mode (currently nothing)

## **`disabledPeriodic()`**
`disabledPeriodic()` is called when the robot enters Disabled mode. It starts all the periodic commands linked to the Disabled mode (currently nothing)

## **`autonomousInit()`**
`autonomousInit()` is called when the robot enters Autonomous Mode. It calls and schedules the autonomous command set in the [robotContainer.java](https://github.com/thucchi-cs/9428CashewChickens/blob/main/src/main/java/frc/robot/RobotContainer.java)

## **`autonomousPeriodic()`**
`autonomousPeriodic()`** is called when the robot enters Autonomous mode. It starts all periodic commands linked to the Autonomous Mode (currently nothing)

## **`teleopInit()`**
`teleopInit()` is called when the robot enters TeleOp mode. It's job is to make sure autonomous is disabled before entering TeleOp.

## **`teleopPeriodic()`**
`teleopPeriodic()` is called when the robot enters TeleOp mode. It's calls commands during TeleOp mode. Currently, it is simply set to output if the robot is in "FastMode", "SlowMode", or "NormalMode" onto the SmartDashboard for purely visual reference.

## **`testInit()`**
`testInit()` is called when the robot enters Test mode. Test mode is used to test commands without fully going into Autonomous Mode or TeleOp mode. Currently it is just set to cancel all other running commands.

## **`testPeriodic()`**
`testPeriodic()` is called when the robot enters Test mode. It runs commands (currently none) periodically during Test mode.

## **`simulationInit()`**
`simulationInit()` is called when the simulated robot starts up. It contains one time commands (currently nothing) for the simulated bot to follow.

## **`simulationPeriodic()`**
`simulationPeriodic()` is called only on the simulated robot. It contains commands ran periodically on the simulated bot. (currently nothing)

Notes
---
- Periodic commands run every 20 milliseconds
- Simulation is not currently supported in this repository. If you are interested in that, please visit our [fork](https://github.com/Ronin-the-Barbarian/9428CashewChickens-Sim), where it does work.
- Basically the difference between Init functions and Periodic functions is that Periodic functions run constantly and Init functions are one time.


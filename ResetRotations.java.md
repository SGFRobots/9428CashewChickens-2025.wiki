# ResetRotations.java
This command resets the rotation of our encoders to zero. Useful when getting the zero position and calculating the offset for the robot. 
## `public class ResetRotations`
- `public ResetRotations` - initilizes the subsystem passed through, used later to reset the encoders to zero.
- `public void initalize()` - Runs when the command is first called, resets the encoders to zero.
- `public void execute()` - Runs after the command is initialized. Required in every command, but is not used here. 
- `public boolean isFinished()` - Checks if the modules are done resetting, then returns True if they are, or False if they are not. 
- `public void end(boolean isFinished)` - used to stop the reset of the encoders, when the command is finished running. Can check to see if the encoders are reset or not, but currently does not. 
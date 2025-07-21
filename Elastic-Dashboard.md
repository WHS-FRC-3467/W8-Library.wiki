# The Dashboard

## Path Generation Preview and Automatic Path Generation
### Path Generation Preview
In Elastic Dashboard, there is a field widget named "Path Generation Preview". When the robot is commanded to run an newly generated path from an `OnTheFlyPathCommand`, it will display that path until the command finishes or is interrupted.

### The pathFindToPose() method
In `DriveCommands.java`, the pathFindToPose method utilizes PathPlannerLib's AutoBuilder to return a command that drives the robot to a target pose. You can also set the command's PathContraints and goal end velocity as well. The command ends when the robot's position is within a tolerance of your choice.

### OnTheFlyPathCommand
This command, when run, takes the robot from its current position and tells it to follow a `PathPlannerPath`. `OnTheFlyPathCommand` subclasses the `Command` class. It accepts:
* A `Drive` subsystem, 
* A `Supplier<Pose2d>` for the robot's current pose,
* A `List<Pose2d>` of waypoint poses - which can be left null if no waypoints are desired,
* A `Pose2d` target or goal pose, 
* A `PathConstraints` object for applying constraints to the automatically generated path, which can also be left null, 
* A `double goalEndVelocity` - the robot's desired velocity at the end of the path, in meters per second.
* A `boolean shouldMirrorPath`, which should be set to `false` unless you want the waypoint and goal poses to be flipped from the left to right or right to left side of an alliance.
* Finally, a `double tolerance`, in meters. The command will end once the robot's pose is within the tolerance or if the command is cancelled.

The Command, _upon initialization_, tells `AutoBuilder`'s `followPath()`to create a path following command. Note that it was much more convienent to make this feature a subclass of `Command` instead of using a Command Factory because of the necessity of creating the path and the path following command _right when you want the robot to start following a new path on the fly, not at the start of runtime_ to ensure the path does not use any outdated pose data.

While when this command begins, it sends its path to `DriveCommands.onTheFlyPath`, and when the command ends, it sets that variable to `null`. The teleop periodic() method in `Robot.java` checks to see if this value is not null. If so, it gets the poses from the on the fly path, and displays all of those poses on the "Path Generation Preview" widget.
* **Fast_DriveToPose_cmd.java**: An autonomous execution wrapping Pathfinding logic. It leverages `DeferredCommand` to resolve the desired target side and slot suppliers at runtime, fetching the correct `Pose2d` from Constants, and immediately dispatching a PathPlanner command to race the robot to the destination.
* **Precise_DriveToPose_cmd.java**: A complex sequence for exacting positional alignments. Step 1 tells PathPlanner to drive to an "Approach Point" offset 0.25 meters from the target. Step 2 initiates the custom `PID_Autopilot_cmd` routine to crawl the final distance with total precision.
* **PID_Autopilot_cmd.java**: A specialized alignment controller that bypasses PathPlanner for granular finish driving. Three independent PID controllers evaluate X, Y, and Rotational errors, outputting a clamped velocity that is passed to the drivetrain as robot-relative `ChassisSpeeds`:
  ```java
  public void execute() {
    Pose2d currentPose = s_Swerve.getState().Pose;

    // 1. Calculate Field-Relative Velocities (PID)
    double xOutput = xController.calculate(currentPose.getX(), targetPose.getX());
    double yOutput = yController.calculate(currentPose.getY(), targetPose.getY());
    double rotationOutput = rotationController.calculate(currentPose.getRotation().getRadians(), targetPose.getRotation().getRadians());

    // Clamp values to maximum designated speeds
    xOutput = Math.max(-MAX_SPEED, Math.min(MAX_SPEED, xOutput));
    yOutput = Math.max(-MAX_SPEED, Math.min(MAX_SPEED, yOutput));
    rotationOutput = Math.max(-MAX_ANGULAR_SPEED, Math.min(MAX_ANGULAR_SPEED, rotationOutput));

    // 2. Convert to Robot-Relative Velocities to ignore Driver Perspective
    ChassisSpeeds robotRelativeSpeeds = ChassisSpeeds.fromFieldRelativeSpeeds(
        xOutput, 
        yOutput, 
        rotationOutput, 
        currentPose.getRotation()
    );

    // 3. Apply Control
    s_Swerve.setControl(driveRequest.withSpeeds(robotRelativeSpeeds));
    // ... controller rumble logic follows
  }


When the robot settles inside the tight tolerances (0.05m and 2 degrees), both Xbox controllers receive heavy rumble feedback.

* **IntakeDefault.java**: Ensures the intake returns to its `LeftFeedPos`/`RightFeedPos` setpoints and the feeder mechanism is stopped to prevent accidental penalties or faults.

* **ShakeFeeder.java**: A `SequentialCommandGroup` that attempts to mechanically clear jammed game elements by oscillating the intake pivot between specialized `ShakeUpPos` and `ShakeDownPos` limits iteratively.

* **ShootOveride.java**: Designed for manual intervention, this command skips safety state checks in the Superstructure. It tells the shooter to spool up to the target RPM based on the calculated distance while independently activating the Kicker and spinning the Spindexer forward.

* **SimpleShoot.java**: Primarily used in debugging, it runs the shooter at a directly specified arbitrary power, spins the spindexer, and operates the kicker without looking up expected RPM targets.
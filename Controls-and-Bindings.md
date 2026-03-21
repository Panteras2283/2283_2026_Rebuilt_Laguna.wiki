* **Driver Joystick**: 
  * Controls general swerve motion via Left Stick Y/X (translation) and Right Stick X (rotation).
  * **Start Button**: Resets the field-centric gyro heading.
  * **A Button**: Engages an X-stance brake mode defensively.
  * **Left Bumper**: Dispatches the Fast `DriveToPose` operation.
  * **Right Bumper**: Dispatches the Precise `DriveToPose` operation to dock with targets.
  * **POV 0 (Up)**: Alternatively executes a Fast DriveToPose to a designated slot mapping.

* **Operator Joystick**:
  * **Left Bumper**: Toggles the superstructure `IDLE` state.
  * **Right Bumper**: Toggles the superstructure `SHOOTING` state.
  * **Y Button**: Runs the manual `ShootOverride` sequence.
  * **X Button**: Manually triggers the Spindexer to run in reverse to clear jams.
  * **A Button**: Initiates the `ShakeFeeder` sequence.
  * **POV 180 (Down)**: Lowers the intake mechanisms and spins the intake feeder.
  * **POV 0 (Up)**: Reverses the feeder to outtake materials.
  * **POV 270 (Left)**: Raises the intake mechanism without spinning the feeder.
# Generated

* **TunerConstants.java**: This file acts as the configuration bedrock for the drivetrain, generated automatically by the 2026 Phoenix Tuner X Swerve Project Generator.
  * It maps out the hardware CAN IDs for the four swerve modules (Drive, Steer, and CANcoder for FrontLeft, FrontRight, BackLeft, BackRight).
  * Key physical constants are established here: a theoretical free speed of 5.51 meters per second at 12V, a drive gear ratio of 5.6, a steer gear ratio of 13.37, and a wheel radius of 2 inches.
  * It applies pre-tuned PID and FeedForward gains (via `Slot0Configs`) utilizing closed-loop Voltage output to assure exact motor responsiveness.
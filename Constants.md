# Constants

* **Constants.java**: Acts as the central repository for static logic variables. 
  * The `AutopilotConstants` class dictates global constraints for the pathfinding system (max velocity of 2.5 m/s, max acceleration of 4 m/s²).
  * It features a 2D array matrix holding predefined target `Pose2d` locations for standard scoring on the Reefscape field.
  * A `flipPoseToRed` algorithm geometrically mirrors these blue-alliance poses for the red-alliance side automatically depending on the active Driver Station alliance.
  * Additionally aggregates all CAN IDs and fixed numerical setpoints for subsystems like the Intake, Kicker, Shooter, and Spindexer.
* **RobotContainer.java**: Acts as the central integration layer. 
  * Instantiates all subsystems, controllers (driver and operator xbox pads), and the telemetry system. 
  * Registers specific routine triggers with PathPlanner’s `NamedCommands` system (such as "Feed", "toggleShoot", "shake feeder", "Feedn't", "toggleIdle") so they can be injected as markers during autonomous paths.
  * Defines the continuous default operation profiles, including the SwerveRequest loops linked to joystick axes, and maps out the physical bindings for all Commands.
* **CommandSwerveDrivetrain.java**: This wraps the baseline CTRE `SwerveDrivetrain` into a WPILib Subsystem so it can be utilized natively in command-based structures. It configures PathPlanner’s `AutoBuilder` using a `PPHolonomicDriveController` (with PID gains of 3.0 for translation and 2.0 for rotation) to handle autonomous trajectories, and exposes methods for injecting vision measurements.
* **Intake.java**: Manages the deployment and intake of game pieces. It operates two TalonFX motors for pivot articulation using a `MotionMagicVoltage` control request (with strict PID and stator limits) to accurately raise/lower the mechanism, and a single TalonFX feeder motor running on a `VelocityVoltage` request to draw pieces in.
* **Kicker.java**: A straightforward subsystem containing a single TalonFX motor that forcefully pushes game pieces upward from the spindexer into the shooter flywheels when commanded.
* **LEDs.java**: Drives physical LED indicators via asynchronous HTTP GET requests made to an external WLED coprocessor IP (`http://10.22.83.100/win&PL=`). It triggers specific macro presets mapping to statuses like Default (Alliance color), Feed, Idle, RTF (Ready To Fire), and Antijam.
* **Shooter.java**: Controls the dual opposed TalonFX flywheels (Left and Right). It enforces strict speed setpoints using `VelocityVoltage` loops and evaluates readiness (`isReadyToFire()`) by verifying if the active RPM is within a tight 15% tolerance of the target RPM. 
* **Spindexer.java**: A revolving piece-indexer powered by a REV SparkFlex utilizing closed-loop velocity configurations. Crucially, it monitors its output current and velocity natively to detect jams; if it exceeds 200 Amps while moving under 20 RPM, it trips a `jammed` boolean.
* **Superstructure.java**: The master state machine combining odometry tracking and multi-subsystem coordination to safely execute shots. 
  * **State Determination Logic**: In `runStateMachine()`, it continuously evaluates driver/operator requests alongside hardware telemetry to select the active state. Notice the automatic unjamming override if the spindexer jams while attempting to shoot:
    ```java
    public void runStateMachine() {
      States state = States.OFF;
      if(wantsShoot && spindexer.jammed && !autoUnjamming){
        autoUnjamming = true;
        unjamTimer.restart();
      }
      if(autoUnjamming && unjamTimer.hasElapsed(0.3)){
        autoUnjamming = false;
        unjamTimer.stop();
      }
      if(wantsUnjam || autoUnjamming){
        state = States.UNJAM;
      } else if(wantsShoot){
        state = States.SHOOTING;
      } else if(wantsIDLE){
        state = States.IDLE;
      } else {
        state = States.OFF;
      }
      // ...
    }
    ```
  * **OFF (`handleOFF`)**: The default safe state. It zeroes the turret angle, commands the shooter, kicker, and spindexer to 0 output, resets various tracking booleans, and sets LEDs to Alliance Default.
  * **IDLE (`handleIDLE`)**: Prepares the robot for a sudden shot. It continuously calculates the aiming solution and tracks the target with the turret, but leaves the flywheels, kicker, and spindexer off to save power. It updates LEDs to the Idle preset.
  * **SHOOTING (`handleSHOOTING`)**: The active firing state. It calculates the moving aiming solution and adjusts the turret. It revs the flywheels to the target RPM mapped from the effective distance. Crucially, it manages the firing interlock:
    ```java
    boolean shooterReady = shooter.isReadyToFire();
    boolean turretLocked = Math.abs(getErrorDegrees()) < 2.0;

    if (shooterReady) {
        hasSpunUp = true;
    }
    
    // Require both the turret to be on-target and the flywheels to have reached their setpoint
    boolean locked = turretLocked && hasSpunUp;

    if (locked) {
      kicker.Kick(0.85);
      spindexer.SpinCW(); 
      leds.RTF();
    } else {
      leds.Default();
      kicker.stop();
      spindexer.stop();
    }
    ```
  * **UNJAM (`handleUNJAM`)**: Handles game piece blockages. Immediately stops the shooter and kicker, runs the spindexer in reverse (CCW), and triggers the Antijam LED preset.
* **TurretSubsystem.java**: Manages the rotation of the shooter using a TalonFX setup with a 38.8889 gear ratio. Software limits prevent over-rotation past forward and backward thresholds, and a `MotionMagicVoltage` profile ensures rapid yet smooth sweeps to the target angles computed by the Superstructure.
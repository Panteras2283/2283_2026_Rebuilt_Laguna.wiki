* **ShootingPhysics.java**: Responsible for dynamically calculating aiming data to execute "shoot-on-the-move" maneuvers. It calculates the turret's true velocity by combining the robot's linear and rotational velocity with the physical offset of the turret's mounting point:
  ```java
  private static ChassisSpeeds getTurretFieldVelocity(
          ChassisSpeeds robotSpeeds, 
          Translation2d offset, 
          Rotation2d robotHeading) {

      double vX_robot = robotSpeeds.vxMetersPerSecond;
      double vY_robot = robotSpeeds.vyMetersPerSecond;
      double omega    = robotSpeeds.omegaRadiansPerSecond;

      // Calculate tangential velocity components caused by robot rotation
      double vX_turret_robot = vX_robot - (omega * offset.getY());
      double vY_turret_robot = vY_robot + (omega * offset.getX());

      Translation2d robotRelVel = new Translation2d(vX_turret_robot, vY_turret_robot);
      Translation2d fieldRelVel = robotRelVel.rotateBy(robotHeading);

      return new ChassisSpeeds(fieldRelVel.getX(), fieldRelVel.getY(), omega);
  }
It then determines the target's time-of-flight based on exit velocity and projects where a game piece will drift, returning a `virtualTarget` pose, a field-relative Turret Angle, and a calculated `effectiveDistance` used for RPM lookup.

* **ShootingTables.java**: Employs an `InterpolatingDoubleTreeMap` acting as an empirical lookup table. It maps the effective distance in meters to expected optimal Flywheel RPMs and Exit Velocities, interpolating values between data points (e.g., matching a 2.5m shot to 8.0 m/s exit velocity at 2400 RPM).
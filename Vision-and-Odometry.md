* **LimelightHelpers.java**: This extensive NetworkTables utility library bridges standard JSON mapping (via Jackson annotations) and low-level WPILib parsing. It unpacks massive JSON dumps into complex objects like `LimelightResults` or `LimelightTarget_Fiducial`, allowing developers to pull granular `PoseEstimate` items. These estimates bundle timestamps, latency records, the average distance to tags, the visual span, and distinct `RawFiducial` arrays describing targeting ambiguities.

* **Vision Subsystem Architecture & Standard Deviations**: 
  * The robot employs a dual-camera setup for odometry localization: a Limelight ("limelight-three") and an Arducam ("arducam_left") leveraging PhotonVision.
  * Before generating data, measurements where the robot's angular velocity exceeds 2.0 radians-per-second are immediately rejected to avoid corruptions from camera motion blur. 
  * **Limelight Implementation**: The codebase extracts WPILib Blue Alliance coordinates using the `MegaTag2` algorithm. In `updateLimelight()`, the drivetrain’s gyro-derived heading is transmitted continuously to the Limelight to stabilize the MegaTag2 estimations. It evaluates standard deviations dynamically via `getLimelightStdDevs`:
    ```java
    private Matrix<N3, N1> getLimelightStdDevs(PoseEstimate estimate) {
        double xyStds;
        double degStds;

        if (estimate.tagCount >= 2) {
            // High trust if multiple tags are visible
            xyStds = 0.05;
            degStds = 3;
        } else {
            // Scale trust based on distance to the single tag
            double dist = estimate.avgTagDist;
            if (dist > 4.0) {
                 xyStds = 1.0; 
                 degStds = 10;
            } else {
                 xyStds = 0.5 + (0.1 * dist);
                 degStds = 5 + (2 * dist);
            }
        }
        return VecBuilder.fill(xyStds, xyStds, Units.degreesToRadians(degStds));
    }
    ```
    Trust is remarkably high if two or more tags are sighted. If only one tag is visible, trust decreases linearly by distance, and plummets if the tag is more than 4.0 meters away.
  * **PhotonVision Implementation**: Uses a `PhotonPoseEstimator` relying on a strict offset transform `kRobotToCam1` configured to the exact geometric mounting point of the Arducam (-0.332x, 0.345y, 0.53z) and angle (-45 degrees roll). The custom `getPhotonStdDevs` logic checks for tag count:
    ```java
    private Matrix<N3, N1> getPhotonStdDevs(EstimatedRobotPose estimate) {
        double xyStds;
        double avgDist = /* ... calculate average target distance ... */;

        if (count >= 2){
            // Trust scales with distance, even for multi-tag
            xyStds = 0.1 + (0.05 * avgDist * avgDist); 
        } else {
            // Single tag: Extract ambiguity
            double ambiguity = estimate.targetsUsed.get(0).getPoseAmbiguity();

            // If ambiguity is high (> 0.2) or invalid (-1), the tag could be flipped.
            if (ambiguity > 0.2 || ambiguity == -1.0) {
                xyStds = 100.0; // Set a massive standard deviation to mathematically ignore this translation
            } else {
                // Scale base trust by distance AND penalize it based on how ambiguous it is.
                xyStds = 0.5 + (0.15 * avgDist * avgDist) + (ambiguity * 10.0);
            }
        }
        // Use a massive number for rotation to trust the Pigeon (Gyro) exclusively
        double degStds = 9999999.0; 

        return VecBuilder.fill(xyStds, xyStds, Units.degreesToRadians(degStds));
    }
    ```
    If a single tag is present and the camera's *pose ambiguity* jumps above 0.2 (indicating a likely flipped calculation axis), a massive 100.0m std deviation is asserted, safely rejecting the bad X/Y data without stopping the loop. The rotation standard deviation is set absurdly high (9999999.0) unconditionally, meaning the system trusts the Drivetrain’s gyro purely for heading and ignores the Arducam's rotation data. 
  * Finally, these filtered, std-deviation-weighted metrics update the WPILib PoseEstimator via `addVisionMeasurement`, enabling precise field location tracking.
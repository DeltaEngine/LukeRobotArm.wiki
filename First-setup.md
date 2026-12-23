# First Setup

Follow these steps to safely power on, and initialize your Luke Robot Arm for the first time.

> **CRITICAL SAFETY NOTE:** On every single power cycle, the robot **must** automatically find its zero-points. **Always ensure the area underneath and surrounding the robot arm is completely clear of obstacles, tools, or cables before plugging it in.** Sudden calibration movements could cause damage if blocked.


## Initialization Sequence

1. **Position the Robot:** Place the robot on a stable, flat surface. Before operation, check that the robotic arm's entire operational envelope is free of obstructions.
2. **Connect the Power:** Plug the **24V power supply** into the main power jack. 
   * *What to expect:*  The robot will instantly enter its automatic calibration state. It will rotate each joint to its extreme mechanical limits to map out its operational boundaries.
3. **Monitor the Vertical Axis:** Once the joints finish calibrating, the vertical axis (up-and-down) will begin its sequence. The carriage will drive all the way to the top limit, and then all the way down to the bottom seat.
4. **Calibration Complete:** Once all axes stop moving, your robot is fully calibrated, homed, and ready for commands!


## Wifi Connection
After Assembling the robot and powering it up you need to connect it to Wi-Fi to start communicating with it, here is how to do so:

1. Go to Wi-Fi Settings on your phone or PC and join LUKE.
2. A page will appear with the available Wi-Fi networks, choose your Wi-Fi to connect Luke to it.
3. Rejoin your Wi-Fi and you are ready to control your Robot.


## Calibration Failure
If your power supply is interrupted, or if the arm hits an unexpected obstacle during bootup, the calibration sequence will fail.

If this happens:

1. Clear any physical obstructions from the workspace.
2. Open your Robot Control Website in your browser.
3. Click the Calibrate button on the control dashboard to force a clean system calibration and restart the homing sequence manually.

## Next Steps

Now that your hardware is active and zeroed out, choose your next path:

* If you have equipped the robot with the camera module: **Proceed to [[Camera calibration]]**
* If you want to start moving the arm right away: **Proceed to [[Control modes]]**
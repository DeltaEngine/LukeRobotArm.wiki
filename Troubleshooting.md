Use this page to find quick fixes for common issues. Check the sections below to get your robot arm back up and running.

Here are some of the common issues:

* [Calibration Failures](#Calibration-Failures)
* [Calibrating the gripper failure](#Calibrating-the-gripper-failure)
* [Connecting through the USB-C Port](#Connecting-through-the-USB-C-Port)

---

## Calibration Failures
If your power supply is interrupted, or if the arm hits an unexpected obstacle during bootup, the calibration sequence will fail.

If this happens: 
1. Clear any physical obstructions from the workspace.  
2. Open your Robot Control Website in your browser. 
3. Click the Calibrate button on the control dashboard to force a clean system calibration and restart the homing sequence manually.

## Calibrating the gripper failure
If you power up the robot some other time and it is stuck and the calibration sequence fails, you can try the calibration button mentioned above, or you can try going to Luke Robot API and execute /calibrate_gripper command.

## Connecting through the USB-C Port
If you are trying to connect your robot to your PC through the USB-C Port and it does not work, check the “Device manager” on your PC and check the Ports (COM & LPT) tab to check if the robot appears or not, if not you might need to Update your Port driver. 
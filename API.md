## Swagger is basically a live menu where you can see what commands exist and try them out directly.

If you go to http://192.168.xx.xx (IP of Luke robot/vision) you will access the swagger of Luke robot/vision.

There are two swaggers, one for the Robot itself (movement) and one for the vision (camera).

## Luke Robot API (Movement)

| Command | Description |
| --- | --- |
| status | Shows the robot readiness, Robot IP, vision IP, available motors and the last LED RGB color and mode. |
| position | Shows the robot's current position, joint angles, column height, active motion, and any queued motions. |
| move | Sends one motion containing ordered commands (grip, move, …) to either queue behind current work, replace it, or resume after a failure. |
| color | Changes the LED strip’s color  located in the cover. |
| parameters | Shows all of the robot's active configuration settings—its physical dimensions, motor speed/torque limits, and gripper type. |
| parameters | Updates and permanently saves one or more robot parameters while the robot is idle, then returns all active parameters. |
| identify_gripper | checks what gripper is currently attached to the robot and automatically updates the robot's active gripper type and gripperHeight value. |
| calibrate_gripper | Starts the gripper open/close calibration routine and saves its min/max position limits. |

---

## Luke Vision API (Camera)

| Command | Description |
| --- | --- |
| beep | Queues a multi-tone alert chime to the onboard speaker |
| speak | PLays an audio that has been pre-saved on the memory. |
| play_audio | Plays an audio of your choice that you upload, but you have to upload a PCM file. |
| voice | Shows what pre-recorded phrase Luke is currently saying, the latest phrase played, a total phrase count, and whether Luke is actively listening. |
| voice | Sends {"suppress": true|false} to mute or unmute Luke's automatic phrases and listening for 60 seconds. |
| color | Changes the camera LED ring color. |
| intrinsics | Reads the camera intrinsics (internal properties of a camera ). |
| extrinsics | Reads the camera's position, where the camera is sitting and which way it is pointing. |
| status | Reads the USB camera's current status, supported modes, frame counters, and recent driver error logs. |
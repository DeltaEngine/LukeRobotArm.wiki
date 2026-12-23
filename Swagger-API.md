## Swagger is basically a live menu where you can see what commands exist and try them out directly.

If you go to http://192.168.xx.xx (IP of Luke robot/vision) you will access the swagger of Luke robot/vision.

There are two swaggers, one for the Robot itself (movement) and one for the vision (camera).

## Luke Robot API (Movement)

| Type | Command | Description |
| --- | --- | --- |
| Get | /status | Shows the robot readiness, Robot IP, vision IP, available motors and the last LED RGB color and mode. |
| Get | /position | Shows the robot's current position, joint angles, column height, active motion, and any queued motions. |
| Post | /move | Sends one motion containing ordered commands (grip, move, …) to either queue behind current work, replace it, or resume after a failure. |
| Post | /color | Changes the LED strip’s color  located in the cover. |
| Get | /parameters | Shows all of the robot's active configuration settings—its physical dimensions, motor speed/torque limits, and gripper type. |
| Post | /parameters | Updates and permanently saves one or more robot parameters while the robot is idle, then returns all active parameters. |
| Post | /identify_gripper | checks what gripper is currently attached to the robot and automatically updates the robot's active gripper type and gripperHeight value. |
| Post | /calibrate_gripper | Starts the gripper open/close calibration routine and saves its min/max position limits. |

---

## Luke Vision API (Camera)

| Type | Command | Description |
| --- | --- | --- |
| Post | /beep | Queues a multi-tone alert chime to the onboard speaker |
| Get | /speak | PLays an audio that has been pre-saved on the memory. |
| Post | /play_audio | Plays an audio of your choice that you upload, but you have to upload a PCM file. |
| Get | /voice | Shows what pre-recorded phrase Luke is currently saying, the latest phrase played, a total phrase count, and whether Luke is actively listening. |
| Post | /voice | Sends {"suppress": true|false} to mute or unmute Luke's automatic phrases and listening for 60 seconds. |
| Post | /color | Changes the camera LED ring color. |
| Get | /intrinsics | Reads the camera intrinsics (internal properties of a camera ). |
| Post | /intrinsics | Sends new camera intrinsics data to set, update, or calibrate the camera with those values. |
| Get | /extrinsics | Reads the camera's position, where the camera is sitting and which way it is pointing. |
| Post | /register | Pairs or reconnects the Vision module with a specific robot using its pairing ID, or clears the saved pairing and Wi-Fi settings to reset it for a new robot. |
| Get | /status | Reads the USB camera's current status, supported modes, frame counters, and recent driver error logs. |
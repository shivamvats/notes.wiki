Frankapy
========

Controllers
------------

1. **goto_pose:** Move the end-eff to a pose in tool frame.
2. **goto_pose_delta:** Apply a given delta transform (in tool frame) to the end-eff.
3. **goto_joints:** Go to a state specified by a list of 7 joint angles.
4. **goto_gripper:** Command the gripper to go to a certain width.
5. **run_guide_mode:** 
6. **run_dynamic_force_position:** commands arm to run dynamic hybrid force position control.
7. **selective_guidance_mode:** Commands the arm to stay in its current position with selective impendances that allow guidance along certain axes.


Steps for Running Franka
------------------------

1. Switch on the main power.
2. `ssh -X iam-lab@iam-reality`, start firefox and open `172.16.0.2`.
3. Run `./bash_scripts/start_control_pc.sh -i iam-reality` inside `frankapy`.
   This opens a ROS connection between the main computed and Franka - we can run scripts now.
4. Unlock the robot in the browser.
5. Press/release the E-stop until the Franka is `blue` - this represents the active mode (`white` mean inactive).
6. Start the kinect: `roslaunch azure_kinect_ros_driver driver.launch`
7. Start the realsense: `roslaunch realsense2_camera rs_aligned_depth.launch`
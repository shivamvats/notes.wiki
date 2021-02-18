Steps for Running Franka
------------------------

1. Switch on the main power.
2. `ssh -X iam-lab@iam-reality`, start firefox and open `172.16.0.2`.
3. Run `./bash_scripts/start_control_pc.sh -i iam-reality` inside `frankapy`.
   This opens a ROS connection between the main computed and Franka - we can run scripts now.
4. Unlock the robot in the browser.
5. Press/release the E-stop until the Franka is `blue` - this represents the active mode (`white` mean inactive).
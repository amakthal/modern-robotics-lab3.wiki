Welcome to the modern-robotics-lab3 Anand

                                  Lab -3
          Working with Python-ROS API and a Simple Pick-and-Place Task
Introduction : 
We have executed a simple pick-and-place task by manipulating individual joint positions and end-effector trajectories by using the ROS interface and Python -Ros interface
Required software’s 
    • Hardware: Interbotix PX100 robot arm
    • Software: ROS2, Python, and Visual Studio Code
    • Simulation Environment: RViz
Procedure 
    1. Launch Robot Arm:
        ◦ Open a terminal and launch the robot arm in simulation using the ros2 launch interbotix_xsarm_control xsarm_control.launch.py robot_model:=px100 use_sim:=true command.
             
    2. Control Joint Positions:
        ◦ Create a Python script (joint_control_px100.py) to control individual joint positions.
        ◦ Use the InterbotixManipulatorXS class to interact with the robot arm.
        ◦ Set desired joint positions in radians using the set_joint_positions() method.









   # Copyright 2022 Trossen Robotics

from interbotix_xs_modules.xs_robot.arm import InterbotixManipulatorXS

def main():
    # Define joint angles in radians. Replace 'joint1', 'joint2', etc. with actual values.
    joint_positions = [0, 0, 0, 0]

    # Initialize the robot with specified model, arm group, and gripper
    bot = InterbotixManipulatorXS(
        robot_model='px100',
        group_name='arm',
        gripper_name='gripper'
    )

    # Move the robot arm to its home pose
    bot.arm.go_to_home_pose()

    # Set the arm to the specified joint positions
    bot.arm.set_joint_positions(joint_positions)

    # Return the arm to its home pose again
    bot.arm.go_to_home_pose()

    # Put the arm into its sleep pose
    bot.arm.go_to_sleep_pose()

    # Shutdown the bot
    bot.shutdown()

if _name_ == '_main_':
    main()
 3. Perform Pick-and-Place Task:
        ◦ Create a Python script (pick_and_place.py) to execute a pick-and-place task.
        ◦ Utilize the set_ee_cartesian_trajectory(),  grasp(), and release() methods to control the end-effector's position and the gripper's actions.
        ◦ Test the script in simulation and then on the physical robot.
# Copyright 2022 Trossen Robotics

from interbotix_xs_modules.xs_robot.arm import InterbotixManipulatorXS
import numpy as np

def main():
    # Initialize the robot with specified model, arm group, and gripper
    bot = InterbotixManipulatorXS(
        robot_model='px100',
        group_name='arm',
        gripper_name='gripper'
    )

    # Move the robot arm to its home pose
    bot.arm.go_to_home_pose()

    # Set the position of the 'waist' joint to π/2 radians
    # You can substitute 'waist' with any of the robot's joints
    bot.arm.set_single_joint_position(joint_name='waist', position=np.pi / 2.0)

    # Define a linear trajectory for the end-effector
    # The end-effector will move along the z-axis by -0.1 meters and x-axis by -0.2 meters
    bot.arm.set_ee_cartesian_trajectory(z=-0.1)
    bot.arm.set_ee_cartesian_trajectory(x=-0.2)

    # Control the gripper to grasp an object
    # TODO: Refer to gripper.py library to understand the meaning of '2.0'
    bot.gripper.grasp(2.0)

    # Move the end-effector back along the z-axis
    bot.arm.set_ee_cartesian_trajectory(z=0.1)
    
    # TODO: Refer to gripper.py library to understand the use of set_pressure() method
    # Set the pressure of the gripper
    bot.gripper.set_pressure(1.0)

    # Release the object with the gripper
    # TODO: Refer to gripper.py library to understand the meaning of '2.0'
    bot.gripper.release(2.0)

    # Return the arm to its home pose and then to its sleep pose
    bot.arm.go_to_home_pose()
    bot.arm.go_to_sleep_pose()

    # Shutdown the bot
    bot.shutdown()

if _name_ == '_main_':
    main()
Can you take the gift and accept my invitation? Only 2 steps, take your free gifts from top-notch activity TEMU Free Gifts and help me get mine!
https://temu.com/s/hgXYgDMFbwCl985
Can you take the gift and accept my invitation? Only 2 steps, take your free gifts from top-notch activity TEMU Free Gifts and help me get mine!
https://temu.com/s/Lfz6f6eP721xIFOj
Can you take the gift and accept my invitation? Only 2 steps, take your free gifts from top-notch activity TEMU Free Gifts and help me get mine!
https://temu.com/s/VW2EzDMFbwW4ct
Results
    • Joint Position Control: The robot successfully moved its joints to specified positions, demonstrating accurate control over individual joints.
    • Pick-and-Place Task: The robot successfully completed the pick-and-place task, demonstrating its ability to grasp, lift, and move objects.
Discussion
    • Python-ROS API: The Python-ROS API provides a user-friendly interface for controlling robotic systems. It simplifies tasks such as joint position control and end-effector manipulation.
    • Task Planning: The pick-and-place task involved careful planning of joint positions and end-effector trajectories to ensure accurate object manipulation.
    • Simulation: Using simulation was crucial for testing and debugging the code without risking damage to the physical robot.
Conclusion
We did the lab successfully demonstrated the capabilities of the Python-ROS API for controlling a robotic arm. By controlling individual joint positions and executing a pick-and-place task, we gained valuable insights into the potential applications of robotics in various domains.

Note : we have faced a small issue of installing proper  python packages and np files
But we over come this  problems with help of given manual instructions by Dr. madi


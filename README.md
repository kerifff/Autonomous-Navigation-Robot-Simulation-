# Autonomous Navigation Robot Simulation

A Java-based autonomous robot simulation developed using the Simbad Robot Simulator. The project focuses on navigation in an unknown environment where the robot must locate a light source while avoiding obstacles along its path.

The robot uses data from light sensors and sonar sensors to make movement decisions in real time. A finite state machine controls its behavior, allowing it to switch between searching for the target, moving toward it, avoiding obstacles, and stopping when the goal is reached.

## Features

* Finite State Machine (FSM) with four states:

  * Orientation
  * Forward Movement
  * Obstacle Following
  * Stop

* Light-based navigation using three light sensors (left, right, and center).

* Obstacle detection through an 8-sensor sonar belt.

* Wall-following obstacle avoidance algorithm that allows the robot to navigate around barriers while maintaining a safety distance.

* Moving-average filtering of light sensor readings to reduce noise and help identify favorable points for leaving obstacle-following mode.

## How It Works

1. The robot rotates until its light sensors indicate that it is facing the direction of the light source.
2. It moves forward toward the target.
3. When an obstacle is detected, it switches to a wall-following behavior.
4. While following the obstacle boundary, the robot continuously evaluates light sensor readings.
5. Once a better path toward the target is identified, it resumes moving directly toward the light source.
6. The robot stops when the target light intensity exceeds a predefined threshold.

## Technologies Used

* Java
* Simbad Robot Simulator
* Java 3D (`javax.vecmath`)

## Concepts Demonstrated

* Autonomous Navigation
* Finite State Machines
* Obstacle Avoidance
* Wall Following
* Sensor-Based Decision Making
* Moving Average Filtering
* Vector Mathematics
* Reactive Robotics

## Requirements

This project was developed using the **Simbad Robot Simulator** and requires the Simbad libraries and dependencies to run.

Required components include:

* Simbad Simulator
* Java Development Kit (JDK)
* Java 3D / `javax.vecmath`

## Running the Project

1. Download and configure the Simbad Robot Simulator.
2. Add the required Simbad and Java 3D libraries to your Java project.
3. Import the source files into your IDE (e.g., IntelliJ IDEA).
4. Run the `Myfirst.java` file, which launches the simulation environment and spawns the robot.

The simulation environment is defined in `Env.java`, while the robot control logic is implemented in `MyRobot.java`.

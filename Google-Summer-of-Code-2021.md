This page lists all the project ideas for Google Summer of Code 2021 corresponding to important milestones in the Webots roadmap. Feel free to propose your own ideas.

# Feature Developer

Pick a feature from the list below or propose your own:

- Improve the [webots2urdf](https://github.com/cyberbotics/urdf2webots) tool to facilitate the conversion of URDF files into Webots PROTO files. This includes the [re-use of mesh files](https://github.com/cyberbotics/urdf2webots/issues/89) instead of converting them, but also a wider compatibility with a large range of URDF files.

- Implement the [Ghost](https://github.com/cyberbotics/webots/issues/2714) node in Webots.

- Implement a native Python programming interface as a replacement of the existing [SWIG](http://www.swig.org/) Python interface. The new Python interface should be designed in a [pythonic](https://stackoverflow.com/questions/25011078/what-does-pythonic-mean) way with both a clean design and a good performance. Only Python 3.x should be supported (no Python 2.7). It should be complete to fully replace the SWIG Python interface. A strong experience with Python is needed for this idea.

- Develop a bridge between [Autoware.Auto](https://www.autoware.auto/) and Webots. As a part of an effort to bring Webots closer to the automotive and [ROS 2](https://index.ros.org/doc/ros2/) community, we want to develop Autoware.Auto integration based on [vehicle_interface](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/tree/master/src/drivers/vehicle_interface) (see [example](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/tree/master/src/drivers/lgsvl_interface)). Besides the integration, the student should develop a few simple examples of autonomous cars utilizing the Autoware.Auto bridge. The package will be integrated into the [webots_ros2](https://github.com/cyberbotics/webots_ros2/) package and published as a part of [Foxy](https://index.ros.org/doc/ros2/Installation/Foxy/), [Galactic](https://index.ros.org/doc/ros2/Releases/Release-Galactic-Geochelone/), and [Rolling](https://index.ros.org/doc/ros2/Installation/Rolling/) ROS 2 distributions. 

- Implement a walking library and demos for the simulated Boston Dynamics [Spot](https://cyberbotics.com/doc/guide/spot) robot in Webots. There are some open-source libraries available to make the Spot walk on flat surfaces and even climb-up stairs: A nice [blog article](https://www.softserveinc.com/en-us/blog/spot-simulation-tools) describes various possibilities. It seems the [MIT Cheetah control algorithm](https://dspace.mit.edu/handle/1721.1/85490) with [champ](https://github.com/chvmp/champ) can be used to make the robot walk on flat surface while [towr](https://github.com/ethz-adrl/towr) will allow the robot to walk on uneven surfaces, climb-up stairs, jump, etc.

- Implement a new model of a [robot](https://cyberbotics.com/doc/guide/robots), a [sensor](https://cyberbotics.com/doc/guide/sensors) or an [actuator](https://cyberbotics.com/doc/guide/actuators) to the added to the Webots library. The chosen device should be a very popular one, so that it will benefit to a large number of users. It should rely on open-source material, so that it can distributed in Webots.

- Implement a new series of nice 3D [object](https://cyberbotics.com/doc/guide/objects) models that could be useful in robotics scenarios. These objects should rely on open-source material, so that they can be distributed in Webots.

# Optimizer

Choose one or several [optimizations](https://github.com/cyberbotics/webots/issues?q=is%3Aopen+is%3Aissue+label%3Aoptimization) to implement and/or propose your own.
Please identify one or several optimizations in your proposal, that you plan to address.
Don't be too ambitious.
Depending on the optimizations, they may be easy to achieve (and hence you can have a list of optimizations) or difficult to achieve (in that case, you may want to address only a single optimization).

# Enhancer

Implement a series of [desired enhancements](https://github.com/cyberbotics/webots/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement).
Enhancements are low hanging fruit that should be fairly easy to implement.
Please identify a precise list of enhancements in your proposal, that you plan to address.
Don't be too ambitious.
Depending on the enhancements, they may be easy to achieve (and hence you can have a long list of enhancements) or difficult to achieve (in that case, your list of enhancements should not be too long and could even include a single item).

# Bug Hunter

Fix a series of [known bugs](https://github.com/cyberbotics/webots/issues?q=is%3Aopen+is%3Aissue+label%3Abug).
Please identify a precise list of bugs in your proposal, that you plan to address and hopefully fix.
Don't be too ambitious.
Depending on the bugs, they may be easy to fix (and hence you can have a long list of easy bugs) or difficult to fix (in that case, your list of bugs should not be too long and could even include a single item).

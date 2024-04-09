# Introdution

Over time, the official documentation for this framework will be available here. 

The Digital Twinnings Stacks are a cluster of scripts that are designed to enable fast and easy data communication integration into Unity3D.
While there are some packages available online, I found them unnecessarily complicated or costly. Luckily, many different communication integrations can be found online, like for example `gpvigano` published his own MQTT implementation ([M2MqttUnity](https://github.com/gpvigano/M2MqttUnity)), which is partially used within DTStacks. However, there are many methods of communication which are integrated (UDP, Serial) or are scheduled to be integrated in the future (ROS#, TCP, OPC-UA). 

However, by having a collection of ready-to-use elements, anyone will be able to integrate any IoT device with their Unity project! 

***
# Table of Content
1. [Home](https://github.com/fate4gle/DTStacks/wiki/Home)
2. [Development Environment Setup](https://github.com/fate4gle/DTStacks/wiki/Development-Environment-Setup)
3. [QuickStart Guide](https://github.com/fate4gle/DTStacks/wiki/Quickstart-Guide)
4. [Technical Concept](https://github.com/fate4gle/DTStacks/wiki/Technical-Concept)
5. [Reference Frames (ROS, DTStacks, Unity)](https://github.com/fate4gle/DTStacks/wiki/Reference-Frames-(ROS,-DTStacks,-Unity))
6. [Robot Operating System](https://github.com/fate4gle/DTStacks/wiki/Robot-Operating-System-(ROS))




# Background

The origin of this framework is the hope to create an easy-to-use tool for home automation/monitoring applications. While this was developed for personal use, it was tested on an industrial setup used as an alternative to [ROS#](https://github.com/siemens/ros-sharp) to establish a communication pipeline to unity-based apps. Mainly for ARVR-research purposes. The project was first initiated as a trial, within the [EIT-MirrorLabs Project](https://www.eitmanufacturing.eu/news-media/activities/mirrorlabs-creating-similar-learning-environment-for-students-all-over-europe-for-human-robot-coproduction/) which resulted in an [official dataset](https://data.4tu.nl/articles/software/Framework_for_the_publication_MirrorLabs_creating_similar_learning_environments_for_students_all_over_Europe_for_human-robot_coproduction/14186807) published by the [Technical University of Delft](https://www.tudelft.nl/en/). However, in here still ROS# was the name of game and the MQTT integration was not reliable at this stage. 

By now, the framework has matured to a level where it serves its purpose neatly and can be used to by developers with minimal level of experience. In practice it was found to be more difficult to set up the external devices for the communication protocol rather than the DTStacks within Unity3D

Below is an example of the achieved synchronization between a UR-10 Manipulator and a hologram projected using a Microsoft HoloLens.

<p align="center">
  <img src="https://github.com/fate4gle/MirrorLabs_Release/blob/v1.2.1f2/RM_Graphics/ML_Robot_Mirror.gif" />
</p>

Due to these industrial efforts, an elaborate stack of the most common message types of ROS is included in the base framework. Furthermore, the 3-stage data flow was implemented, to simplify the switching between different communication modules without having to adapt the entire scene in Unity.





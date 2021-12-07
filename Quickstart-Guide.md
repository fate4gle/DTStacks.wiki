# Prerequisits 
* Unity 2018.1 (or later)
* Visual Studio 2017 (or later) with "Game development with Unity" workload

For more information regarding setting up the development environment, please visit the [Development Environment Setup](https://github.com/fate4gle/DTStacks/wiki/Development-Environment-Setup) wiki page.


***

# Create a new project in Unity 

To create a new project, open Unity Hub, navigate to the project tab and click on the `New` button at the top right.
Choose your desired project setup and click on `Create` to instruct unity to create the new project automatically.

# Including DTStacks

You can choose to download DTStacks in multiple ways. Either by cloning the repository, download the repo as a complete .zip file or simply download the packages you desire by licking on it in the list below:

* <a id="raw-url" href="https://github.com/fate4gle/DTStacks/archive/refs/tags/V1.0.zip">Complete DTStacks</a> , including all available extensions.

Note: This list will be extended with separate modules, once dedicated packages for specific use cases are released. (E.g. an extension for ROS, home automation, etc).

Once downloaded, unpack the zip file and simply drag the DTStacks folder in your Unity project folder. Unity will automatically take care of importing all files accordingly. Once the import is completed, DTStacks is ready to be used.

# Create a communication pipeline
To simplify and speed up development efforts, DTStacks includes a message generator that allows a user to construct new messages, publishers, and subscribers using a simple interface. With only a couple of clicks, a new communication pipeline can be created!

To get started, click on the new tab `DTStacks`, navigate to `Create`, and click on `Message`. 

<p align="center">
  <img src="https://github.com/fate4gle/MirrorLabs_Release/blob/main/RM_Graphics/DTStack_Message.gif" />
</p>

This will open a new editor window where a new message can be configured, do this to your liking.
<p align="center">
  <img src="https://github.com/fate4gle/MirrorLabs_Release/blob/main/RM_Graphics/DTStack_MessageCreation.gif" />
</p>



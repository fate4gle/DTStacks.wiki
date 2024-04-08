<p align="center">
  <img src="https://github.com/fate4gle/MirrorLabs_Release/blob/v1.2.1f2/RM_Graphics/ML_Robot_Mirror.gif" />
</p>

A key advantage of `MQTT` is the easy integration of it within projects and the flexibility it therefore provides. This was a core reason for the [EIT-MirrorLabs Project](https://www.eitmanufacturing.eu/news-media/activities/mirrorlabs-creating-similar-learning-environment-for-students-all-over-europe-for-human-robot-coproduction/) to use DTStacks as an alternative to the commonly used [ROS#](https://github.com/siemens/ros-sharp) extension for Unity. Not to mention that it is also the reason for DTStacks having an elaborated [ROS](https://www.ros.org/) stack.



# Setup ROS for MQTT
[ROS](https://www.ros.org/) is a free, open-source software package that can be installed on [Linux](https://www.linux.org/) machines (or [Virtual Machines](https://www.virtualbox.org/) running [Linux](https://www.linux.org/)). It is used to control robots or robotic installations of all kinds, from drones to manipulators and automated guided vehicles.
To get started with ROS, please download and install the latest [ROS-package](http://wiki.ros.org/ROS/Installation) by following the installation guide. 
Once ROS is installed, proceed by installing the [ROS-Mqtt_Bridge](http://wiki.ros.org/mqtt_bridge)[Depriciated] or the replacement [mqtt_client](https://github.com/ika-rwth-aachen/mqtt_client) which currently requires to install the [fork](https://github.com/ahmad-ra/mqtt_client) by [ahmad-ra](https://github.com/ahmad-ra).

## MQTT_Bridge Installation [Depriciated]
To install the `mqtt_bridge`, either follow the instructions below or the instructions of the [original repository](https://github.com/groove-x/mqtt_bridge/tree/master) where they are taken from.

_If you want to follow the original repository, make sure to switch the branch to suit your needs. Note: Anything after `ROS Melodic` (e.g. `ROS Noetic`) is based on `Python 3`. Hence, if you are using `ROS Melodic` or any older Distro, switch the branch to `Python 2.7` as shown below:_
<p align="center">
  <img src="https://github.com/fate4gle/DTStacks/blob/devel/RM_Graphics/Unity_ROS_MQTTBridgeBranch.gif" width="300" height="300" />
</p>

Start by installing the relevant mqtt-client library:
```
$ sudo apt-get install mosquitto mosquitto-clients
```


Install the python modules: _(Navigate to the folder where the `requirements.txt` file is located and execute the line below there..)_

```
$ pip install -r requirements.txt
```

Once the installation is completed, open the `config.yaml` file and replace the content with the the follow:

```yaml
mqtt:
  client:
    protocol: 4               # MQTTv311
  connection:
    host: test.mosquitto.org  # Broker Address
    port: 1883                # Broker Port
    keepalive: 60
  account:
    username:                 # Leave Empty if broker is open
    password:                 # Leave Empty if broker is open

bridge:
#Standard bridges
  # joint_states
  - factory: mqtt_bridge.bridge:RosToMqttBridge   # Forward from ROS to MQTT
    msg_type: sensor_msgs.msg:JointState
    topic_from: /joint_states                     # ROS topic
    topic_to: ros/robot/joint_states              # MQTT topic
  - factory: mqtt_bridge.bridge:MqttToRosBridge   # Forward MQTT to ROS
    msg_type: sensor_msgs.msg:JointState
    topic_from: unity/robot/joint_states          # MQTT topic
    topic_to: /unity/joint_states                 # ROS topic
  # odom
  - factory: mqtt_bridge.bridge:RosToMqttBridge   # Forward from ROS to MQTT
    msg_type: nav_msgs.msg:Odometry
    topic_from: /odom                             # ROS topic
    topic_to: ros/robot/odom                      # MQTT topic
  - factory: mqtt_bridge.bridge:MqttToRosBridge   # Forward MQTT to ROS
    msg_type: nav_msgs.msg:Odometry
    topic_from: unity/robot/odom                  # MQTT topic
    topic_to: /unity/odom                         # ROS topic
```

_Note: Enter the details of your mqtt-broker! If you do not have a broker installed, the [mosquitto-broker](https://mosquitto.org/) is available for free and works great._

This configuration file will automatically set up ROS to forward any `odometry` and `jointState` messages via the `mqtt_bridge` between MQTT broker and ROS.  

***

With the configuration completed, edit the `.launch` file of your `ROS` simulation to include the `mqtt_bridge`:

```yaml
<launch>
  <node name="mqtt_bridge" pkg="mqtt_bridge" type="mqtt_bridge_node.py" output="screen">
    <rosparam file="/path/to/config.yaml" command="load" />
  </node>
</launch>
```

This concludes the setup of `ROS` for `MQTT`!


# ROS Messages
The DTStacks framework includes a variety of the standard [ROS messages](http://wiki.ros.org/msg) which can be found and inspected under [DTStacks/DataType/ROS/Messages](https://github.com/fate4gle/DTStacks/tree/main/DataType/ROS/Messages).

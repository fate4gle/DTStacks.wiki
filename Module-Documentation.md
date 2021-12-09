In the following, the major modules will be described. Primarily, the `Publisher` and `Subscriber` modules!

# M2MqttUnity
As stated background section of the home page of this wiki, DTStacks is built partially on top of the raw integration of the [eclipse-paho m2mqtt](https://github.com/eclipse/paho.mqtt.m2mqtt) project for which `gpvigano` published his raw integration into unity ([M2MqttUnity](https://github.com/gpvigano/M2MqttUnity). However, to accommodate a simplified workflow, modifications have been made, primarily to enable less experienced developers to get started without headaches. Or at least less of them. However, it is of course still possible for anyone to further modify these!

# Clients

## Configuration

All publishers by default (even when created using the `publisher generation tool`), have a standardized inspector section to configure and establish a connection to a broker. To get hints/clues to each individual field, simply hover the cursor above the name and a tooltip will give a brief description of the field in question.

<p align="center">
  <img src="https://github.com/fate4gle/DTStacks/blob/devel/RM_Graphics/Unity_PublisherTooltip.gif" />
</p>

The meaning and function of all individual fields and options will be described below:

### MQTT Broker Configuration
Here all parameters which concern contacting the broker are entered.
#### `string`  Broker Address 
 The IP address (if within a local network) or the URL where the `Broker` is listing at. If a URL is used, use raw URLs without the prefix. Hence, `test.mosquitto.org` instead of `https://test.mosquitto.org` or `mqtt://test.mosquitto.org`. This will be handled internally for you.
#### `int`  Broker Port 
 The port at which the `Broker` is listening. Many `Brokers` by default listen at port `1883` non-encrypted and `8883` for encrypted
#### `bool`  Is Encrypted
If enabled, the client will try to establish an [TSL/SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security) secured connection. For this a certificate is necessary. Using this, the message is significantly more secure than an open connection if sensitive data will be transferred. More information on how to create these certificates can be obtained [here](https://betterprogramming.pub/how-to-create-ssl-certificates-for-development-861237235933)

### Connection Parameters

#### Connection Delay
#### Timeout On Connect
#### Auto Connect
#### Mqtt User Name
#### Mqtt Password
#### Topic
#### Auto Test

### Publisher only

#### Is Using Continous Update
#### Update Frames





## Publishers

The publisher module is designed to solemnly send the specified information to an MQTT broker. It is NOT intended to be used for processing anything or directly interacting with game objects in Unity. The only interaction it is supposed to have within a unity scene is requesting the relevant information from a dedicated handler. 
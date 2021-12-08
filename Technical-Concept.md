`Digital Twins` or `Cyber-Physical systems` require a variety of different input methods. MQTT is just one of them. Hence, this framework is designed to enable an easy/quick switch between different communication methods. (E.g. Changing between `MQTT`, `Serial`, `ROS#` or plain `UDP datagrams`) 

In an ideal situation, only the communication module needs to be exchanged, while the data pipeline itself remains identical within unity. 

# 3-Stage Pipeline

Centered around the aforementioned philosophy, the 3-Stage pipeline is used (`DATA-> Subsciber -> Handler -> Writer(s)`): 

<p align="center">
  <img src="https://github.com/fate4gle/MirrorLabs_Release/blob/main/RM_Graphics/DTStacksSubscriber.jpg" />
</p>
 
In essence, the data entry/exit point is three stages away from the actuator. Looking at the figure above, this means our data enters via the subscriber module, which is only designed to establish the connection to the MQTT broker, receive new messages, serialize it to a predefined message (`FeedData()` to a `C# class`) and forward this message (`C# class`) to a handler. 
The handler is where the message is actually processed, e.g. if the message contains information for more than a single writer (`Actuator`), the distribution of this message will happen in the handler. 
As a final step, the prepared information is applied to an object using one or more `Writers`. 

More information regarding the individual steps are provided below

## Data Entry and message overrides

For example, we create a new sample `Message` including a publisher and subscriber for it:

<p align="center">
  <img src="https://github.com/fate4gle/DTStacks/blob/devel/RM_Graphics/Unity_MessageGenerator.gif" />
</p>

<p align="center">
  <img src="https://github.com/fate4gle/DTStacks/blob/devel/RM_Graphics/Unity_MessageGenerator.gif" />
</p>


### Subsciber
The resultant `Subscriber` which will be created will look like this:



```C#
using UnityEngine;
using System.Collections;

using DTStacks.UnityComponents.Communication.MQTT;
using DTStacks.DataType.Generic.Custom;

namespace DTStacks.UnityComponents.Generic.Subscriber.Custom
{
    public class SomeMessageSubscriber : DTS_MQTTSubscriber   // Derived from the DTS_MQTTSubscriber 
    {
        public SomeMessage Msg;                               // The new message

        public void FeedData(string s)                        // Feeds the data into the message
        {
            Msg.FeedDataFromJSON(s);
        }

        public override void ProcessMessage(string msg)        // This void will be called when data was received
        {
            FeedData(msg);
        }

        // Use this for extras during initialization
        public override void ExtendedStart()
        {

        }

        // Extended Update function, will be executed after regular update
        public override void ExtendedUpdate()
        {

        }
    }
}
```

As a new user, we do not have to care about what is going on under the hood, but essentially, the new data package is pre-processed and forwarded to the 
void `ProcessMessage(string msg)`. From here, the data is simply forwarded to the `FeedData(string msg)` void, which feeds the data to the actual message `C# class`. 

### Message
Next, within the message, the `FeedDataFromJSON(string msg)` is triggered within the actual Message class:

```C#
using System;                                           
using UnityEngine;
using DTStacks.DataType.Templates;                  //Provides the message template
using DTStacks.DataType.Generic.Geometry;

// Automatically includes all DTStacks namespaces to prevent errors.
using DTStacks.DataType.Generic.Helpers;
using DTStacks.DataType.Generic.Math;
using DTStacks.DataType.Generic.Navigation;

// Automatically includes all ROS namesapces, since it was enabled in the message-creator window
using DTStacks.DataType.ROS.Messages.std_msgs;
using DTStacks.DataType.ROS.Messages.nav_msgs;
using DTStacks.DataType.ROS.Messages.geometry_msgs;
using DTStacks.DataType.ROS.Messages.sensor_msgs;

namespace DTStacks.DataType.Generic.Custom
{
    [Serializable]
    public class SomeMessage : Message
    {
        public string myString;
        public float myFloat;

        public SomeMessage() { }
    }
}
```

Where the `Message class` we derive our `custom messages` from looks like this:

```C#
using System;
using UnityEngine;

namespace DTStacks.DataType.Templates
{
    [Serializable]
    public class Message
    {
        /// <summary>
        /// Overwrite the properties of the derived Message of type <c>DTStacks.DataType.Templates.Message</c>
        /// </summary>
        /// <param name="s">The JSON string</param>
        public void FeedDataFromJSON(string s)
        {
            JsonUtility.FromJsonOverwrite(s, this);
        }
        /// <summary>
        /// Generates a JSON-string based on the properties of the class derived from <c>DTStacks.DataType.Templates.Message</c>
        /// </summary>
        /// <returns name = "jsonString">The JSON-string containing all data in hierachical order</returns>
        public string CreateJSONFromData()
        {
            string jsonString = JsonUtility.ToJson(this);
            return jsonString;
        }
    }
}
```

The base `Message` class only has two dedicated functions, Overriding itself with a JSON-String and creating a JSON-String from itself. This functionality is copied to our custom message since it is derived from the base class. 

### JSON Overrides




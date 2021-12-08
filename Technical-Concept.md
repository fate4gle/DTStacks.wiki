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




```C#
using UnityEngine;
using System.Collections;

using DTStacks.UnityComponents.Communication.MQTT;
using DTStacks.DataType.Generic.Custom;


namespace DTStacks.UnityComponents.Generic.Publisher.Custom
{
    public class SomeMessagePublisher : DTS_MQTTPubilsher
    {
        public SomeMessage Msg;
        public string GetData()
        {
            return Msg.CreateJSONFromData();
        }

        public override void InitPublishing()
        {
            base.InitPublishing();
            PublishMsg(GetData());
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


 


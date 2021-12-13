Since reference frames are not necessarily identical across the linked systems, within this framework multiple Vector2, Vector3, and Quaternion classes are available. (Including converters between each of them to enable an easy exchange of information.) 
As a simple example, Unity uses a reference frame where the y-axis is pointing upwards and z-forwards which in ROS is the other way around. Hence, all vectors and angles sent between these two environments need to be adapted for the other. 

# Vectors and Angles in Messages

When creating a new message using the `message-creator` tool, users can specify whether ROS, DTStacks, or non shall be preferred for the classes which make up the new `message-class`. If ROS is preferred, all `Vectors` and `Quaternions` will be `DTStacks.Datatype.ROS` `Vectors` and `Quaternions`. In the same sense, if DTStacks is preferred, these will be `DTStacks.Datatype.Generic` `Vectors` and `Quaternions`.  If non is preferred, these will be taken from the standard `UnityEngine`. 

_Please note, as of this stage, the ROS-Geometry is currently replaced by the DTStacks version. This will be changed with the next major update!_

# Converters

For each type of these classes, conversion functions/extensions are available. These conversions can be accessed simply by the `Vector` itself. E.g.
`myUnityVector3 = myROSVector3.ROS2Unity();`  

Where the ROS2Unity() conversion is established like this:

```C#
using UnityEngine;

namespace DTStacks.UnityComponents.Converters
{
    public static partial class ROSHelpers {
        /// <summary>
        /// Convert a DTStack-type Vector3 to a <c>UnityEngine.Vector3</c>
        /// </summary>
        /// <param name="rosVector3"> ROS Vector3 of type <c>DTStacks.DataType.Generic.Geometry.Vector3</c> in right-handed coordinate system</param>
        /// <returns name="unityVector3"> UnityEngine.Vector3 </returns>
        public static Vector3 ROS2Unity(this DTStacks.DataType.Generic.Geometry.Vector3 rosVector3)
        {
            Vector3 unityVector3 = new Vector3(rosVector3.x, rosVector3.z, rosVector3.y);
            return unityVector3;
        }

        /// <summary>
        /// Right-handed Vector3 to a <c>UnityEngine.Vector3</c> (left-handed)
        /// </summary>
        /// <param name="rosVector3"> ROS Vector3 in right-handed coordinate system</param>
        /// <returns name="unityVector3"> <c>UnityEngine.Vector3</c></returns>
        public static Vector3 ROS2Unity(this Vector3 rosVector3)
        {
            Vector3 unityVector3 = new Vector3(rosVector3.x, rosVector3.z, rosVector3.y);
            return unityVector3;
        }

        /// <summary>
        /// Converts <c>DTStacks.DataType.Generic.Geometry.Quaternion</c> to a <c>UnityEngine.Quaternion</c>
        /// </summary>
        /// <param name="rosQuaternion"> ROS Quaternion as type of <c>DTStacks.DataType.Generic.Geometry.Quaternion</c></param>
        /// <returns name="unityQuaternion"> Quaternion as type of <c>UnityEngine.Quaternion</c></returns>
        public static Quaternion ROS2Unity(this DTStacks.DataType.Generic.Geometry.Quaternion rosQuaternion)
        {
            Quaternion unityQuaternion = new Quaternion(rosQuaternion.x, rosQuaternion.y, rosQuaternion.z, rosQuaternion.w);
            return unityQuaternion;
        }
    }
}
```

While within the Unity-ROS conversion is always including the interchange of the `Y-Axis` and `Z-Axis` these are fixed within the converter class. However, the `DTStacks` conversions are left open, since for the specific use-case these may need to be adapted. As such, these classes can be modified by the developer easily by adapting the following to your liking.
```C#
public static DTStacks.DataType.Generic.Geometry.Vector3 Vector2DTStacks(this UnityEngine.Vector3 a)
{
   DTStacks.DataType.Generic.Geometry.Vector3 b = new DTStacks.DataType.Generic.Geometry.Vector3(a.x, a.y, a.z);
   return b;
}
```
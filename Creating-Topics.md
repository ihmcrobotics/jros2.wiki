Topics consist of a name and a type and allow Publishers and Subscriptions to discover each other and communicate. Topic names must always begin with a leading forward slash, similar to a root directory on a filesystem.

Example topic names:
`/camera1/color/raw_image`,
`/camera1/depth/camera_info`,
`/my_robot/position`,
`/chatter`

### Creating a ROS2Topic
To create a ROS2Topic, pass a name (**with a leading forward-slash**) and the ROS2Message type class.
```java
ROS2Topic<Int32> topic = new ROS2Topic("/my_topic", Int32.class);
```

It is possible to create a ROS2Topic building off of another ROS2Topic.
```java
 // Topic: /camera1 (untyped)
ROS2Topic<?> cameraTopic = new ROS2Topic<>("/camera1");

 // Topic: /camera1/color (untyped)
ROS2Topic<?> colorTopic = cameraTopic.appendedWith("color");

 // Topic: /camera1/depth (untyped)
ROS2Topic<?> depthTopic = cameraTopic.appendedWith("depth");

 // Topic: /camera1/color/image_raw (type Image)
ROS2Topic<Image> colorImageTopic = colorTopic.appendedWith("image_raw").withType(Image.class);

 // Topic: /camera1/color/camera_info (type CameraInfo)
ROS2Topic<CameraInfo> colorInfoTopic = colorTopic.appendedWith("camera_info").withType(CameraInfo.class);

 // Topic: /camera1/depth/image_raw (type Image)
ROS2Topic<Image> depthImageTopic = depthTopic.appendedWith("image_raw").withType(Image.class);

 // Topic: /camera1/depth/camera_info (type CameraInfo)
ROS2Topic<CameraInfo> depthInfoTopic = depthTopic.appendedWith("camera_info").withType(CameraInfo.class);
```

Note: A ROS2Topic must have a class type declared (use #withType(Class) or pass it into the constructor) in order to use it with a [ROS2Publisher](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers) or [ROS2Subscription](https://github.com/ihmcrobotics/jros2/wiki/Creating-Subscriptions).
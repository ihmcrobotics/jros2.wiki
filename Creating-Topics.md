Topics consist of a name and a message type and allow [Publishers](Creating-Publishers) and [Subscriptions](Creating-Subscriptions) to discover each other and communicate.

Topic names follow the ROS 2 naming rules and are validated when a publisher or subscription is created (not when constructing the `ROS2Topic`):
- **Absolute names** start with `/`: `/camera1/color/image_raw`, `/my_robot/position`, `/chatter`
- **Relative names** are resolved against the node's namespace: `chatter` on a node in `/robot` resolves to `/robot/chatter`
- **Private names** start with `~`: `~/status` on node `talker` in `/robot` resolves to `/robot/talker/status`
- **Substitutions**: `{node}`, `{ns}`, and `{namespace}` are expanded using the node name and namespace

Invalid topic names (such as names with spaces or hyphens like `/my-topic`) throw `IllegalArgumentException` when creating a publisher or subscription. Within a single DDS participant (one node or one `ROS2Context`), a resolved topic name can only be used with one message type.

## Creating a ROS2Topic

Pass a topic name and the `ROS2Message` type class:

```java
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);
```

You can also build topics incrementally from a base `ROS2Topic`:

```java
// Topic: /camera1 (untyped)
ROS2Topic<?> cameraTopic = new ROS2Topic<>("/camera1");

// Topic: /camera1/color (untyped)
ROS2Topic<?> colorTopic = cameraTopic.appendedWith("color");

// Topic: /camera1/depth (untyped)
ROS2Topic<?> depthTopic = cameraTopic.appendedWith("depth");

// Topic: /camera1/color/image_raw (type sensor_msgs.Image)
ROS2Topic<sensor_msgs.Image> colorImageTopic = colorTopic.appendedWith("image_raw").withType(sensor_msgs.Image.class);

// Topic: /camera1/color/camera_info (type sensor_msgs.CameraInfo)
ROS2Topic<sensor_msgs.CameraInfo> colorInfoTopic = colorTopic.appendedWith("camera_info").withType(sensor_msgs.CameraInfo.class);

// Topic: /camera1/depth/image_raw (type sensor_msgs.Image)
ROS2Topic<sensor_msgs.Image> depthImageTopic = depthTopic.appendedWith("image_raw").withType(sensor_msgs.Image.class);

// Topic: /camera1/depth/camera_info (type sensor_msgs.CameraInfo)
ROS2Topic<sensor_msgs.CameraInfo> depthInfoTopic = depthTopic.appendedWith("camera_info").withType(sensor_msgs.CameraInfo.class);
```

A `ROS2Topic` must have a message type declared (via constructor or `withType(Class)`) before passing it to `createPublisher` or `createSubscription`.

## Topic QoS

A `ROS2Topic` can carry a default QoS profile. It propagates through `appendedWith`, `prependedWith`, `insert`, and `withType` unless overridden with `withQoS(...)`:

```java
ROS2Topic<sensor_msgs.Image> imageTopic = new ROS2Topic<>("/camera/image", sensor_msgs.Image.class)
    .withQoS(ROS2QoSProfile.SENSOR_DATA);

// QoS propagates to derived topics
ROS2Topic<sensor_msgs.Image> rawTopic = imageTopic.appendedWith("raw");

// Publishers and subscriptions use topic.getQoS() by default
ROS2Publisher<sensor_msgs.Image> publisher = node.createPublisher(rawTopic);
ROS2Subscription<sensor_msgs.Image> subscription = node.createSubscription(rawTopic, reader -> {
    sensor_msgs.Image msg = reader.read();
});
```

To override QoS for a single endpoint, pass an explicit `ROS2QoSProfile` to `createPublisher` or `createSubscription`, or derive a topic with `topic.withQoS(...)`.

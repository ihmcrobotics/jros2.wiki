Publishers allow you to send data to [Subscriptions](https://github.com/ihmcrobotics/jros2/wiki/Creating-Subscriptions) on the same topic and domain ID.

### Creating a ROS2Publisher
Creating a ROS2Publisher requires a [ROS2Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes) and [ROS2Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics). The publisher is typed with the message type of the ROS2Topic.
```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<Int32> topic = new ROS2Topic("/my_topic", Int32.class);

ROS2Publisher<Int32> publisher = node.createPublisher(topic);
```

### Publishing a message
Publishing a message is as easy as creating an instance of the message and calling the publish method.
```java
// Create the new message object and update the value inside of it
Int32 msg = new Int32();
msg.setData(123);

// We can publish as many as we want
for (int i = 0; i < 100; ++i)
  publisher.publish(msg);
```

### Destroying a ROS2Publisher
A publisher is destroyed when the node used to create the publisher is closed. In most cases it is not necessary to explicitly destroy a publisher. However, in case you want to release the resources held by a publisher before closing the node, ROS2Node provides the destroyPublisher(publisher) method. Be sure to call the method using the node that created the publisher.

### Publishing from multiple threads
If you share a publisher among multiple Java threads, you may be wondering if it is safe to call publish(msg) at any point in time. All of the API in jros2 is designed to be thread safe. In the case of ROS2Publisher, it contains a synchronized write buffer, which makes it safe to call publish(msg) from your threads at any time and at any rate.

### Async API
Want to publish at high rates with a non-blocking API? Try [AsyncROS2Node and AsyncROS2Publisher](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API).
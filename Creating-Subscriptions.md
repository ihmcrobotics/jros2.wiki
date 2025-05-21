Subscriptions allow you to receive data from [Publishers](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers) on the same topic and domain ID.

## Creating a ROS2Subscription
Creating a ROS2Subscription requires a [ROS2Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes) and [ROS2Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics). The subscription is typed with the message type of the ROS2Topic.

```
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<Int32> topic = new ROS2Topic("/my_topic", Int32.class);

node.createSubscription(topic, reader -> {
  // Subscription callback (this runs when the subscription receives a message)
  Int32 msg = reader.read();
});
```

### Allocation-free pattern
```
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<Int32> topic = new ROS2Topic("/my_topic", Int32.class);
Int32 reusableMsg = new Int32();

node.createSubscription(topic, reader -> {
  reader.read(reusableMsg); // This version of read does not allocate any heap memory  
});
```
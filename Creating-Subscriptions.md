Subscriptions allow you to receive data from [Publishers](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers) on the same topic and domain ID.

### Creating a ROS2Subscription
Creating a ROS2Subscription requires a [ROS2Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes) and [ROS2Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics). The subscription is typed with the message type of the ROS2Topic.

#### The two types of subscriptions
##### Type 1 (using ROS2SubscriptionCallback)
This is the default approach for creating subscriptions. You are given full control of the message allocation and reading the message from the underlying buffer into a Java object (de-serialization of the message).

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<Int32> topic = new ROS2Topic("/my_topic", Int32.class);

node.createSubscription(topic, reader -> {
  // Subscription callback (this runs when the subscription receives a message)

  // There are 2 read() methods.
  // read() with no args allocates a new message Java object and de-serializes the buffer into the message object.
  // read(T) takes a T message type class and de-serializes the buffer into it. This allows you to reuse a message object if you store it as a field, for example.

  Int32 msg = reader.read();
  System.out.println(msg);
});
```

##### Type 2 (using ROS2SubscriptionCallbackSampler)
This is the shorthand way for creating subscriptions. In the callback, it gives you the already de-serialized instance of the message. Call this approach a '**subscription sampler**,' or simply a '**sampler**.'

Internally, this approach uses the Type 1 createSubscription() and manages a single instance of the <T> message type class and a ROS2SubscriptionCallback.

This method is always allocation-free. It reuses the same Java object for the message sample each time it receives a message.

```java
[...]
node.createSubscriptionSampler(topic, msg -> {
  // Subscription callback (this runs when the subscription receives a message)
  // Do whatever you want with the msg

  System.out.println(msg);
});
```

### Destroying a ROS2Subscription
A subscription is destroyed when the node used to create the subscription is closed. In most cases it is not necessary to explicitly destroy a subscription. However, in case you want to release the resources held by a subscription before closing the node, ROS2Node provides the destroySubscription(subscription) method. Be sure to call the method using the node that created the subscription.
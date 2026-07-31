Publishers allow you to send data to [Subscriptions](https://github.com/ihmcrobotics/jros2/wiki/Creating-Subscriptions) on the same topic and domain ID.

## Creating a ROS2Publisher
Creating a ROS2Publisher requires a [ROS2Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes) and [ROS2Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics). The publisher is typed with the message type of the ROS2Topic.

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);

ROS2Publisher<std_msgs.Int32> publisher = node.createPublisher(topic);
```

## Creating a Publisher with QoS Profile
You can specify a Quality of Service profile when creating a publisher:

```java
ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/my_topic", std_msgs.String_.class);
ROS2QoSProfile qos = ROS2QoSProfile.BEST_EFFORT; // or DEFAULT, RELIABLE

ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic, qos);
```

**Topic QoS (jros2 1.4.0+):** You can also attach a QoS profile to the topic itself with `withQoS()`. Publishers and subscriptions created from that topic use `topic.getQoS()` by default:

```java
ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/my_topic", std_msgs.String_.class)
    .withQoS(ROS2QoSProfile.BEST_EFFORT);

ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic); // uses BEST_EFFORT
```

Available preset QoS profiles:
- `ROS2QoSProfile.DEFAULT` - system defaults
- `ROS2QoSProfile.RELIABLE` - reliable delivery
- `ROS2QoSProfile.BEST_EFFORT` - best effort (typical for sensor streams)

You can also build custom QoS profiles:

```java
ROS2QoSProfile customQos = new ROS2QoSProfile();
customQos.reliability(ROS2QoSProfile.Reliability.BEST_EFFORT);
customQos.durability(ROS2QoSProfile.Durability.TRANSIENT_LOCAL);
customQos.history(ROS2QoSProfile.History.KEEP_LAST);
customQos.depth(10);

ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic, customQos);
```

## Publishing a Message
Publishing a message is as easy as creating an instance of the message and calling the publish method.

```java
// Create the new message object and update the value inside of it
std_msgs.Int32 msg = new std_msgs.Int32();
msg.setData(123);

// We can publish as many as we want
for (int i = 0; i < 100; ++i)
  publisher.publish(msg);
```

## Publishing from Multiple Threads
All of the API in jros2 is designed to be thread safe. ROS2Publisher contains a synchronized write buffer, making it safe to call publish(msg) from multiple threads at any time and at any rate.

## Subscriber Discovery

### Waiting for a Subscriber

You can wait for a subscriber to be discovered before publishing:

```java
ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic);

// Wait up to 5000ms for a subscriber to be discovered
boolean discovered = publisher.waitForSubscriber(5000);
if (discovered) {
    System.out.println("Subscriber found!");

    std_msgs.String_ msg = new std_msgs.String_();
    msg.setData("Hello!");
    publisher.publish(msg);
} else {
    System.out.println("Timeout: No subscriber found");
}
```

### Discovery Callbacks

Get notified when a subscriber is matched with your publisher:

```java
ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic);

// Set callback that fires when a subscriber is discovered
publisher.setOnPublicationMatchedCallback(() -> {
    System.out.println("Subscriber discovered!");
});
```

**Note:** If a subscriber is already matched when you set the callback, it will fire immediately.

### Checking Subscriber Status

You can check how many subscribers are currently matched:

```java
int matchedSubscribers = publisher.getPublicationMatchedStatus();
System.out.println("Currently matched with " + matchedSubscribers + " subscriber(s)");
```

## Destroying a ROS2Publisher
A publisher is destroyed when the node used to create the publisher is closed. In most cases it is not necessary to explicitly destroy a publisher. However, in case you want to release the resources held by a publisher before closing the node, ROS2Node provides the destroyPublisher(publisher) method.

## Async API
Want to publish at high rates with a non-blocking API? Try [AsyncROS2Node and AsyncROS2Publisher](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API).

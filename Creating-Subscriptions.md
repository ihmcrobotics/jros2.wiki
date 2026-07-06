Subscriptions allow you to receive data from [Publishers](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers) on the same topic and domain ID.

## Creating a ROS2Subscription
Creating a ROS2Subscription requires a [ROS2Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes) and [ROS2Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics). The subscription is typed with the message type of the ROS2Topic.

### The two types of subscriptions
#### Type 1 (using ROS2SubscriptionCallback)
This is the default approach for creating subscriptions. **You are given full control of the message allocation** and reading the message from the underlying buffer into a Java object (de-serialization of the message).

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);

ROS2Subscription<std_msgs.Int32> subscription = node.createSubscription(topic, reader -> {
  // Subscription callback (runs when the subscription receives a message)

  // There are 2 read() methods:
  // read() with no args allocates a new message Java object and de-serializes the buffer into it
  // read(T) takes a T message type class and de-serializes the buffer into it (allows reuse)

  std_msgs.Int32 msg = reader.read();
  System.out.println("Received: " + msg.getData());
});
```

#### Type 2 (using ROS2SubscriptionCallbackSampler)
This is the shorthand way for creating subscriptions. In the callback, it gives you the already de-serialized instance of the message. Call this approach a **subscription sampler**, or simply a **sampler**.

Internally, this approach uses Type 1 createSubscription() and manages a single instance of the message type class and a ROS2SubscriptionCallback.

**This method is always allocation-free.** It reuses the same Java object for the message sample each time it receives a message.

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);

node.createSubscriptionSampler(topic, msg -> {
  // Subscription callback (runs when the subscription receives a message)
  // The msg object is reused for each callback

  System.out.println("Received: " + msg.getData());
});
```

## Creating a Subscription with QoS Profile

You can specify a Quality of Service profile when creating a subscription:

```java
ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/my_topic", std_msgs.String_.class);
ROS2QoSProfile qos = ROS2QoSProfile.BEST_EFFORT;

node.createSubscription(topic, qos, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
});
```

**Topic QoS (jros2 1.4.0+):** QoS attached to the topic with `withQoS()` is used by default when you omit an explicit QoS argument:

```java
ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/my_topic", std_msgs.String_.class)
    .withQoS(ROS2QoSProfile.BEST_EFFORT);

node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
});
```

## Reading Messages

### Method 1: Allocate new message each time
```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read(); // Allocates new message
    System.out.println(msg.getData());
});
```

### Method 2: Reuse message object (allocation-free)
```java
std_msgs.String_ reusableMsg = new std_msgs.String_();

node.createSubscription(topic, reader -> {
    reader.read(reusableMsg); // Reuses the message object
    System.out.println(reusableMsg.getData());
});
```

### Method 3: Reuse message object and read sample metadata (jros2 1.3.0+)

Use `SampleInfo` to access per-sample metadata such as source and reception timestamps:

```java
std_msgs.String_ reusableMsg = new std_msgs.String_();
SampleInfo sampleInfo = new SampleInfo();

node.createSubscription(topic, reader -> {
    if (reader.read(reusableMsg, sampleInfo)) {
        System.out.println(reusableMsg.getData());
        System.out.println("Source timestamp (ns): " + sampleInfo.getSourceTimestampNanos());
    }
});

// Close SampleInfo when the subscription/node is no longer needed
sampleInfo.close();
```

You can also call `subscription.read(msg, sampleInfo)` when polling a subscription outside its callback.

### Method 4: Use subscription sampler (simplest, allocation-free)
```java
node.createSubscriptionSampler(topic, msg -> {
    // msg is automatically reused
    System.out.println(msg.getData());
});
```

## Checking for Messages

You can check if a subscription has received data:

```java
ROS2Subscription<std_msgs.Int32> subscription = node.createSubscription(topic, reader -> {
    // Handle message
});

if (subscription.hasHadData()) {
    System.out.println("Subscription has received at least one message");
}
```

## Reading Latest Message

Read and discard all but the most recent message:

```java
std_msgs.String_ msg = new std_msgs.String_();
int messagesSkipped = subscription.readLatest(msg);
System.out.println("Skipped " + messagesSkipped + " messages, got latest: " + msg.getData());
```

## Subscription Statistics

ROS2Subscription provides statistics about received messages:

```java
Statistics stats = new Statistics();

// Get message size statistics
subscription.readStatistics(MessageStatisticsProvider.MessageMetadataType.SIZE, stats);
System.out.println("Average message size: " + stats.getMean() + " bytes");

// Get message period statistics
subscription.readStatistics(MessageStatisticsProvider.MessageMetadataType.PERIOD, stats);
System.out.println("Average period: " + stats.getMean() + " ms");

// Get message age statistics (latency)
subscription.readStatistics(MessageStatisticsProvider.MessageMetadataType.AGE, stats);
System.out.println("Average age: " + stats.getMean() + " ms");

// Reset statistics
subscription.resetStatistics();
```

## Publisher Discovery

### Waiting for a Publisher

You can wait for a publisher to be discovered before continuing execution:

```java
ROS2Subscription<std_msgs.String_> subscription = node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
});

// Wait up to 5000ms for a publisher to be discovered
boolean discovered = subscription.waitForPublisher(5000);
if (discovered) {
    System.out.println("Publisher found!");
} else {
    System.out.println("Timeout: No publisher found");
}
```

### Discovery Callbacks

Get notified when a publisher is matched with your subscription.

**Simple callback** (fires on match only):

```java
ROS2Subscription<std_msgs.String_> subscription = node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
});

// Set callback that fires when a publisher is discovered
subscription.setOnSubscriptionMatchedCallback(() -> {
    System.out.println("Publisher discovered!");
});
```

**Match and unmatch events** (jros2 1.3.0+):

Pass a `ROS2SubscriptionMatchedCallback` when creating the subscription to receive match and removal events, including the remote publisher's `Guid`:

```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
}, (subscription, publicationGuid, matched) -> {
    if (matched)
        System.out.println("Publisher matched");
    else
        System.out.println("Publisher removed");
});
```

For custom QoS, use the four-argument overload: `createSubscription(topic, callback, matchedCallback, qosProfile)`.

**Note:** If a publisher is already matched when you set the callback, it will fire immediately.

### Checking Publisher Status

You can check how many publishers are currently matched:

```java
int matchedPublishers = subscription.getSubscriptionMatchedStatus();
System.out.println("Currently matched with " + matchedPublishers + " publisher(s)");
```

## Destroying a ROS2Subscription
A subscription is destroyed when the node used to create the subscription is closed. In most cases it is not necessary to explicitly destroy a subscription. However, in case you want to release the resources held by a subscription before closing the node, ROS2Node provides the destroySubscription(subscription) method.

```java
node.destroySubscription(subscription);
```

## Thread Safety

Subscription callbacks are thread-safe and called from internal ROS 2 threads. If you need to update UI or shared state from a callback:

### Desktop applications
```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    
    // Update shared state with proper synchronization
    synchronized (lock) {
        sharedData = msg.getData();
    }
});
```

### Android applications
```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    
    // Update UI on main thread
    runOnUiThread(() -> {
        textView.setText(msg.getData());
    });
});
```

## Examples

### Simple subscriber
```java
try (ROS2Node node = new ROS2Node("subscriber")) {
    ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/chatter", std_msgs.String_.class);
    
    node.createSubscriptionSampler(topic, msg -> {
        System.out.println("Received: " + msg.getData());
    });
    
    // Keep running
    Thread.sleep(60000);
}
```

### Multiple subscriptions
```java
ROS2Node node = new ROS2Node("multi_subscriber");

node.createSubscriptionSampler(
    new ROS2Topic<>("/topic1", std_msgs.Int32.class),
    msg -> System.out.println("Topic 1: " + msg.getData())
);

node.createSubscriptionSampler(
    new ROS2Topic<>("/topic2", std_msgs.Float64.class),
    msg -> System.out.println("Topic 2: " + msg.getData())
);

node.createSubscriptionSampler(
    new ROS2Topic<>("/topic3", std_msgs.String_.class),
    msg -> System.out.println("Topic 3: " + msg.getData())
);
```

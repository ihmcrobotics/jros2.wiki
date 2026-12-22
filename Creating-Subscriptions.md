Subscriptions receive data from [Publishers](Creating-Publishers) on the same topic and domain ID.

## Creating a ROS2Subscription

Creating a `ROS2Subscription` requires a [ROS2Node](Creating-Nodes) and a typed [ROS2Topic](Creating-Topics).

### Type 1: Callback with `ROS2MessageReader` (Full Control)

You control message allocation and deserialization:

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);

ROS2Subscription<std_msgs.Int32> subscription = node.createSubscription(topic, reader -> {
    // read() allocates a new message; read(reusableMsg) reuses an existing one (allocation-free)
    std_msgs.Int32 msg = reader.read();
    System.out.println("Received: " + msg.getData());
});
```

### Type 2: Subscription Sampler (Allocation-Free Shorthand)

`createSubscriptionSampler` manages one reused message instance internally and passes it directly to your callback:

```java
node.createSubscriptionSampler(topic, msg -> {
    // msg is reused on every callback (allocation-free)
    System.out.println("Received: " + msg.getData());
});
```

### Type 3: Polling (No Callback)

Create a subscription without a callback and poll it with `read(...)` or `readLatest(...)`:

```java
ROS2Subscription<std_msgs.Int32> subscription = node.createSubscription(topic);
std_msgs.Int32 msg = new std_msgs.Int32();

if (subscription.read(msg))
{
    System.out.println("Received: " + msg.getData());
}
```

## Quality of Service (QoS)

`ROS2QoSProfile.DEFAULT` is `RELIABLE`, `VOLATILE`, `KEEP_LAST(10)` for subscriptions as well as publishers (matching `rclcpp`). A `RELIABLE` subscription will **not** receive from `BEST_EFFORT` publishers (such as most camera and sensor drivers); pass `ROS2QoSProfile.SENSOR_DATA` or `ROS2QoSProfile.BEST_EFFORT` for those:

```java
ROS2Topic<sensor_msgs.Image> topic = new ROS2Topic<>("/camera/image_raw", sensor_msgs.Image.class);

node.createSubscription(topic, reader -> {
    sensor_msgs.Image msg = reader.read();
    // handle image
}, ROS2QoSProfile.SENSOR_DATA);
```

If QoS is attached to the topic via `topic.withQoS(...)`, it is used automatically when you omit the explicit `ROS2QoSProfile` argument. For `KEEP_LAST` subscriptions, jros2 sets Fast-DDS's `allocated_samples` to the history depth, so keep `depth` small on large-message topics (such as camera images).

## Reading Messages

### Allocate a new message each time
```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
});
```

### Reuse a message object (allocation-free)
```java
std_msgs.String_ reusableMsg = new std_msgs.String_();

node.createSubscription(topic, reader -> {
    if (reader.read(reusableMsg))
    {
        System.out.println(reusableMsg.getData());
    }
});
```

### Read message and `SampleInfo` metadata (allocation-free)
Use `SampleInfo` to read source/reception timestamps, sample states, and RTPS sample identities (`getSampleIdentity`, `getRelatedSampleIdentity`). Close `SampleInfo` when you are done with it:

```java
std_msgs.String_ reusableMsg = new std_msgs.String_();
SampleInfo sampleInfo = new SampleInfo();

node.createSubscription(topic, reader -> {
    if (reader.read(reusableMsg, sampleInfo))
    {
        System.out.println(reusableMsg.getData());
        System.out.println("Source timestamp (ns): " + sampleInfo.getSourceTimestampNanos());
    }
});

// Close SampleInfo after the subscription/node is closed
sampleInfo.close();
```

`subscription.read(msg, sampleInfo)` also works when polling outside a callback.

### Reading the Latest Message (Polling)

Discard older queued samples and read only the most recent one:

```java
std_msgs.String_ msg = new std_msgs.String_();
int samplesRead = subscription.readLatest(msg);
if (samplesRead > 0)
{
    System.out.println("Read latest (" + samplesRead + " taken): " + msg.getData());
}
```

### Checking Status and Malformed Samples

```java
boolean receivedAny = subscription.hasHadData();
int unread = subscription.getUnreadMessageCount();
long malformed = subscription.getMalformedSampleCount();
```

In callback mode, jros2 takes every sample and invokes your callback once per sample; any sample the callback does not read is still consumed (matching `rclcpp`), so `getUnreadMessageCount()` stays near `0`. Truncated, malformed, or out-of-bounds samples are dropped, logged, and counted by `getMalformedSampleCount()`.

## Subscription Statistics

Statistics are disabled by default. Enable them with `setStatisticsEnabled(true)` before reading:

```java
subscription.setStatisticsEnabled(true);

Statistics stats = new Statistics();

subscription.readMessageSizeStatistics(stats);
System.out.println("Average size: " + stats.get(Statistics.StatisticDataType.AVERAGE) + " bytes");

subscription.readMessagePeriodStatistics(stats);
System.out.println("Average period: " + stats.get(Statistics.StatisticDataType.AVERAGE) + " ms");

subscription.readMessageAgeStatistics(stats);
System.out.println("Average age: " + stats.get(Statistics.StatisticDataType.AVERAGE) + " ms");

// Or query a single metric directly (allocation-free):
double maxAge = subscription.getMessageAge(Statistics.StatisticDataType.MAXIMUM);

subscription.resetStatistics();
```

## Publisher Discovery

### Waiting for a Publisher

```java
boolean matched = subscription.waitForPublisher(5000);
if (matched)
{
    System.out.println("Publisher found!");
}
```

### Match and Unmatch Callbacks

Pass a `ROS2SubscriptionMatchedCallback` when creating the subscription to receive match and removal events along with the remote publisher's `Guid`:

```java
node.createSubscription(topic, reader -> {
    std_msgs.String_ msg = reader.read();
    System.out.println(msg.getData());
}, (subscription, publicationGuid, matched) -> {
    // Copy publicationGuid with Guid.set(publicationGuid) if you need to store it
    if (matched)
        System.out.println("Publisher matched");
    else
        System.out.println("Publisher removed");
});
```

With custom QoS, use the four-argument overload: `createSubscription(topic, callback, matchedCallback, qosProfile)`.

## Threading and Callback Rules

- Data callbacks run on the Fast-DDS receive thread by default. Pass an `Executor` (such as `ROS2CallbackExecutor`) via `ROS2NodeOptions.callbackExecutor(...)` to offload data callbacks to your own worker thread(s).
- From inside a callback you may publish, destroy endpoints (publishers, subscriptions, services, clients, actions), and close nodes or contexts (`close()` finishes native teardown on a background thread after the callback returns).
- Creating an endpoint (publisher, subscription, service, client, or action) on the **same participant** (same node or same `ROS2Context`), or on the publishing participant whose `publish()` invoked the callback synchronously under [intraprocess delivery](Intraprocess-Delivery), from an inline callback throws `IllegalStateException` instead of deadlocking Fast-DDS. Use a `callbackExecutor` if a callback must create endpoints on that participant.
- On Android, dispatch UI updates from callbacks using `runOnUiThread(...)`.

## Destroying a ROS2Subscription

Subscriptions are destroyed automatically when their `ROS2Node` is closed. To destroy one earlier:

```java
node.destroySubscription(subscription);
```

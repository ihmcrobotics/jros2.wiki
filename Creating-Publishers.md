Publishers send data to [Subscriptions](Creating-Subscriptions) on the same topic and domain ID.

## Creating a ROS2Publisher

Creating a `ROS2Publisher` requires a [ROS2Node](Creating-Nodes) and a typed [ROS2Topic](Creating-Topics):

```java
ROS2Node node = new ROS2Node("my_node");
ROS2Topic<std_msgs.Int32> topic = new ROS2Topic<>("/my_topic", std_msgs.Int32.class);

ROS2Publisher<std_msgs.Int32> publisher = node.createPublisher(topic);
```

## Quality of Service (QoS)

Specify a QoS profile when creating a publisher, or attach one to the `ROS2Topic` with `withQoS(...)`:

```java
ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/my_topic", std_msgs.String_.class);
ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic, ROS2QoSProfile.SENSOR_DATA);
```

`ROS2QoSProfile.DEFAULT` (and `new ROS2QoSProfile()`) is `RELIABLE`, `VOLATILE`, `KEEP_LAST(10)`, matching `rclcpp`.

Available preset profiles (matching `rmw` presets):

| Preset | History | Reliability | Durability |
|---|---|---|---|
| `DEFAULT`, `RELIABLE`, `SERVICES_DEFAULT` | `KEEP_LAST(10)` | `RELIABLE` | `VOLATILE` |
| `BEST_EFFORT` | `KEEP_LAST(10)` | `BEST_EFFORT` | `VOLATILE` |
| `SENSOR_DATA` | `KEEP_LAST(5)` | `BEST_EFFORT` | `VOLATILE` |
| `PARAMETERS`, `PARAMETER_EVENTS` | `KEEP_LAST(1000)` | `RELIABLE` | `VOLATILE` |
| `ACTION_STATUS_DEFAULT` | `KEEP_LAST(1)` | `RELIABLE` | `TRANSIENT_LOCAL` |
| `ROSOUT` | `KEEP_LAST(1000)` | `RELIABLE` | `TRANSIENT_LOCAL`, lifespan 10 s |
| `CLOCK` | `KEEP_LAST(1)` | `BEST_EFFORT` | `VOLATILE` |
| `SYSTEM_DEFAULT` | Fast-DDS defaults | Fast-DDS defaults | Fast-DDS defaults |

Presets are immutable (calling setters on a preset throws `UnsupportedOperationException`). Copy a preset or construct a new profile to customize it:

```java
ROS2QoSProfile customQos = new ROS2QoSProfile(ROS2QoSProfile.RELIABLE);
customQos.durability(ROS2QoSProfile.Durability.TRANSIENT_LOCAL);
customQos.depth(20);

ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic, customQos);
```

## Publishing a Message

Reuse a message instance across publishes to avoid allocations:

```java
std_msgs.Int32 msg = new std_msgs.Int32();
msg.setData(123);

for (int i = 0; i < 100; ++i)
{
    publisher.publish(msg);
}
```

Strings are serialized as UTF-8. Strings containing a NUL character (`\0`) cannot be serialized and throw `IllegalArgumentException` (matching `rclcpp`).

## Publishing from Multiple Threads

`ROS2Publisher.publish(msg)` is thread-safe and serializes and writes under a `ReentrantLock`, so multiple threads can publish concurrently on the same publisher without allocation.

## Subscriber Discovery

### Waiting for a Subscription

Wait up to a timeout (in milliseconds) for at least one matching subscription to be discovered:

```java
ROS2Publisher<std_msgs.String_> publisher = node.createPublisher(topic);

boolean matched = publisher.waitForSubscription(5000);
if (matched)
{
    std_msgs.String_ msg = new std_msgs.String_();
    msg.setData("Hello!");
    publisher.publish(msg);
}
```

### Checking Matched Subscriptions

```java
int matchedSubscriptions = publisher.getPublicationMatchedStatus();
System.out.println("Currently matched with " + matchedSubscriptions + " subscription(s)");
```

## Publisher Statistics

Message statistics (size, period, age) are disabled by default. Enable them per publisher when needed:

```java
publisher.setStatisticsEnabled(true);

Statistics stats = new Statistics();
publisher.readMessageSizeStatistics(stats);
System.out.println("Average size: " + stats.get(Statistics.StatisticDataType.AVERAGE) + " bytes");

double avgPeriod = publisher.getMessagePeriod(Statistics.StatisticDataType.AVERAGE);
publisher.resetStatistics();
```

## Destroying a ROS2Publisher

Publishers are destroyed automatically when their `ROS2Node` is closed. To destroy a publisher earlier, call `node.destroyPublisher(publisher)`.

## Async API

For non-blocking, allocation-free publishing in real-time loops, see [Non-blocking and Allocation-Free API](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API).

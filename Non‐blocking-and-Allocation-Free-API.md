# Non-blocking and Allocation-Free API

`AsyncROS2Node` and `AsyncROS2Publisher` are for realtime loops that need publish to return quickly and avoid garbage-collection pauses.

A normal `ROS2Publisher.publish()` serializes and sends on the calling thread. That can add jitter. `AsyncROS2Publisher` copies into a pre-allocated queue and returns; a background thread does the serialize/send work.

Trade-offs: more memory (queued message buffers), an extra thread, and dropped messages if the queue overflows.

## Creating a node and publisher

```java
import us.ihmc.jros2.*;
import std_msgs.Float64;

AsyncROS2Node node = new AsyncROS2Node("async_node");
// AsyncROS2Node node = new AsyncROS2Node("async_node", 42); // with domain ID

ROS2Topic<Float64> topic = new ROS2Topic<>("/sensor_data", Float64.class);

// Default queue capacity is 64
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic);

// Or set capacity explicitly (useful for high-rate publishing)
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);

Float64 msg = new Float64();
msg.setData(1.234);
publisher.publish(msg); // returns immediately
```

Queue capacity is a trade-off among publish rate, how long serialize/send takes, and memory. Large messages (for example images) need smaller queues or you will use a lot of RAM:

```
Memory per publisher ~= queueCapacity * message_size
```

Close the node when finished (`node.close()`) so the publish thread is shut down and resources are released.

## How it works

1. On create, the publisher pre-allocates `queueCapacity` message instances.
2. `publish()` copies into the next free slot and wakes the publish thread.
3. The background thread serializes and sends, then reuses the slot.

```
User Thread (Realtime)          Background Publish Thread
     |                                    |
     | publisher.publish(msg)             |
     |-------------------------->         |
     | [Copy to queue]                    |
     | [Return immediately]               |
     |                                    |
     |                              [Take next queued message]
     |                              [Serialize and send]
     |                                    |
```

The publish thread runs at `Thread.NORM_PRIORITY + 1`.

## Queue overflow

If you publish faster than the background thread can drain the queue, newer publishes are dropped (non-blocking) and a warning is logged at most once per second:

```
WARNING: AsyncROS2Publisher (async_node) has exceeded the queue capacity of 10.
You may be either publishing messages too fast or using intraprocess mode with
a time-consuming subscription callback.
```

Raise capacity, lower publish rate, or keep intraprocess subscription callbacks short.

## Subscriptions

Subscriptions on `AsyncROS2Node` are the same as on `ROS2Node`:

```java
node.createSubscription(topic, reader -> {
    Float64 msg = reader.read();
    System.out.println("Received: " + msg.getData());
});
```

With intraprocess delivery, a slow callback can stall the publish path and fill the queue.

## When to use it

Use `AsyncROS2Node` for high-rate sensor publishing or control loops where jitter matters.

Prefer a normal `ROS2Node` for low rates, tight memory budgets, or when you cannot tolerate dropped publishes on overflow.

## See Also

- [Creating Nodes](Creating-Nodes)
- [Creating Publishers](Creating-Publishers)
- [Creating Subscriptions](Creating-Subscriptions)
- [Intraprocess Delivery](Intraprocess-Delivery)
- [jros2 Settings](jros2-Settings)

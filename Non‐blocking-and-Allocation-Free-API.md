# Non-blocking and Allocation-Free API

jros2's hot paths (publishing, receiving, CDR serialization/deserialization, and statistics) allocate zero bytes on the Java heap in steady state. `AsyncROS2Node`, `AsyncROS2Publisher`, and `ROS2CallbackExecutor` are designed for real-time control loops that need bounded latency and no GC pauses.

## Non-blocking Publishing (`AsyncROS2Node`)

A standard `ROS2Publisher.publish()` serializes and writes on the calling thread. `AsyncROS2Publisher` copies the message into a pre-allocated ring buffer and returns immediately; a dedicated publish thread handles serialization and native writes.

```java
import us.ihmc.jros2.*;
import std_msgs.Float64;

AsyncROS2Node node = new AsyncROS2Node("async_node");
// Or configure node options and a custom ThreadFactory (e.g. real-time scheduling):
// AsyncROS2Node node = new AsyncROS2Node("async_node", ROS2NodeOptions.defaults().domainId(42), rtThreadFactory);

ROS2Topic<Float64> topic = new ROS2Topic<>("/sensor_data", Float64.class);

// Default queue capacity is 64; set explicitly based on publish rate and message size
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 16);

Float64 msg = new Float64();
msg.setData(1.234);

// Non-blocking publish (returns immediately; drops if full)
publisher.publish(msg);

// Or use offer() to check whether the message was queued
boolean queued = publisher.offer(msg);
long dropped = publisher.getDroppedMessageCount();
```

Queue memory scales as roughly `queueCapacity * message_size`, so use small capacities for large messages such as camera images. `AsyncROS2Node` also supports services, parameters, and actions (their internal DDS writes remain synchronous).

### How It Works

1. On creation, `AsyncROS2Publisher` pre-allocates `queueCapacity` message slots. Each slot grows its internal sequences/strings once on first use, so warm up the publisher with at least `queueCapacity` representative messages during setup if your control loop must not allocate.
2. `publish()` / `offer()` deep-copies the message into the next slot and signals the parked publish thread.
3. The publish thread (default priority `Thread.NORM_PRIORITY + 1`, accessible via `node.getPublishThread()`) serializes and sends each queued slot.
4. `node.close()` drains queued messages for up to 2 seconds before shutting down the publish thread.

### Queue Overflow

If you publish faster than the publish thread can drain the queue, newer messages are dropped without blocking, `offer()` returns `false`, `getDroppedMessageCount()` increments, and a rate-limited warning is logged. Raise `queueCapacity`, lower the publish rate, or offload slow intraprocess callbacks.

## Allocation-Free Callback Execution (`ROS2CallbackExecutor`)

Standard JDK executors (`ThreadPoolExecutor`, `Executors.newSingleThreadExecutor()`, etc.) allocate a queue node per submitted task. To run subscription callbacks off the Fast-DDS receive thread without allocating, pass a `ROS2CallbackExecutor`:

```java
ROS2CallbackExecutor executor = new ROS2CallbackExecutor("callbacks");
// Or specify worker count, ring capacity, and a real-time ThreadFactory:
// ROS2CallbackExecutor executor = new ROS2CallbackExecutor("callbacks", 1, 1024, rtThreadFactory);

ROS2Node node = new ROS2Node("control_node", ROS2NodeOptions.defaults().callbackExecutor(executor));
// Close node first, then executor.close()
```

## Allocation-Free Patterns in Control Loops

After setup and warm-up, stick to these patterns to stay at zero heap allocation:
- **Subscriptions**: reuse one message object with `reader.read(reusableMsg)`, `reader.read(reusableMsg, sampleInfo)`, or `subscription.readLatest(reusableMsg)` (or use `createSubscriptionSampler`). Avoid no-arg `read()` and `readLatest()`, which allocate a new message.
- **Strings**: read string fields as `CharSequence` via the `StringBuilder` getter (`msg.getFrameId()`) and write via `setFrameId(CharSequence)` / `setFrameId(String)`. Avoid `*AsString()` and `IDLStringSequence.toStringArray()`.
- **Statistics**: enable with `setStatisticsEnabled(true)`, then read into a reused `Statistics` instance via `readMessageSizeStatistics(stats)` / `readMessagePeriodStatistics(stats)` / `readMessageAgeStatistics(stats)` or call `getMessageSize(...)` / `getMessagePeriod(...)` / `getMessageAge(...)`.
- **Epsilon GC**: processes with bounded non-hot-path heap usage can run on HotSpot with `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC -Xms256m -Xmx256m -XX:+AlwaysPreTouch` (verified by `:jros2-test:allocationTest`).

## See Also

- [Creating Nodes](Creating-Nodes)
- [Creating Publishers](Creating-Publishers)
- [Creating Subscriptions](Creating-Subscriptions)
- [Intraprocess Delivery](Intraprocess-Delivery)
- [Large Messages and Shared Memory](Large-Messages-and-Shared-Memory)
- [jros2 Settings](jros2-Settings)

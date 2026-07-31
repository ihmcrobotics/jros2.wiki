# Non-blocking and Allocation-Free API

jros2 provides an alternative node implementation optimized for **realtime applications** that require **deterministic performance** and **minimal latency**. The `AsyncROS2Node` and `AsyncROS2Publisher` classes offer non-blocking, allocation-free publishing that is safe for use in realtime loops.

## Why Use AsyncROS2Node?

Standard `ROS2Publisher` blocks the calling thread while serializing and sending messages. For realtime applications, this blocking behavior can cause jitter and missed deadlines.

`AsyncROS2Publisher` solves this by:
- **Non-blocking**: Publishing returns immediately, delegating work to a dedicated thread
- **Allocation-free**: Pre-allocates message buffers to avoid garbage collection pauses; as of jros2 1.5.1+, the background publish thread also waits without allocating (lock-free queue + `LockSupport.park`/`unpark`)
- **Realtime safe**: No locks or blocking calls in the publish path (after initialization)

**Trade-offs:**
- Uses more memory (pre-allocated message queue)
- Uses more CPU (dedicated publish thread)
- Messages may be dropped if queue overflows

## Creating an AsyncROS2Node

```java
import us.ihmc.jros2.*;

// Create async node (same constructors as ROS2Node)
AsyncROS2Node node = new AsyncROS2Node("async_node");

// With domain ID
AsyncROS2Node node = new AsyncROS2Node("async_node", 42);
```

## Creating an AsyncROS2Publisher

### Default Queue Capacity (64 messages)

When you omit queue capacity, `createPublisher(topic, qos)` uses a default of **64** messages.

```java
import us.ihmc.jros2.*;
import std_msgs.Float64;

AsyncROS2Node node = new AsyncROS2Node("async_node");

ROS2Topic<Float64> topic = new ROS2Topic<>("/sensor_data", Float64.class);
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic);

// Publish (returns immediately)
Float64 msg = new Float64();
msg.setData(1.234);
publisher.publish(msg);
```

### Custom Queue Capacity

For higher-frequency publishing, increase the queue capacity:

```java
// Create publisher with 100-message queue
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);
```

Choose queue capacity based on:
- **Publish rate**: Higher rate = larger queue
- **Message processing time**: Slower network/serialization = larger queue
- **Memory constraints**: Larger queue = more memory per publisher

## Performance Comparison

### Standard ROS2Publisher (Blocking)

```java
ROS2Node node = new ROS2Node("sync_node");
ROS2Publisher<Float64> publisher = node.createPublisher(topic);

Float64 msg = new Float64();

// Realtime loop
while (running) {
    msg.setData(sensor.read());

    // BLOCKS until message is serialized and sent
    // May cause jitter in realtime loop
    publisher.publish(msg);

    Thread.sleep(1); // 1000 Hz loop
}
```

### AsyncROS2Publisher (Non-blocking)

```java
AsyncROS2Node node = new AsyncROS2Node("async_node");
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);

Float64 msg = new Float64();

// Realtime loop
while (running) {
    msg.setData(sensor.read());

    // Returns immediately - message queued for background thread
    // Minimal jitter in realtime loop
    publisher.publish(msg);

    Thread.sleep(1); // 1000 Hz loop
}
```

## How It Works

### Message Queue

`AsyncROS2Publisher` maintains a pre-allocated ring buffer of message objects:

1. **Initialization**: Pre-allocates `queueCapacity` message instances
2. **publish()**: Copies message data into next buffer slot, queues task
3. **Background thread**: Processes queued tasks, serializes and sends messages
4. **Ring buffer**: Reuses message objects to avoid allocation

### Thread Architecture

```
User Thread (Realtime)          Background Publish Thread
     |                                    |
     | publisher.publish(msg)             |
     |-------------------------->         |
     | [Copy to queue]                    |
     | [Return immediately]               |
     |                                    |
     |                              [Poll task / park if idle]
     |                              [Serialize message]
     |                              [Send via Fast-DDS]
     |                                    |
```

The publish thread runs at `Thread.NORM_PRIORITY + 1` (slightly elevated priority) to ensure timely processing of queued messages.

## Queue Overflow Handling

If the queue fills up (publishing faster than the background thread can process), messages will be **dropped** instead of blocking:

```java
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 10);

// Publish 100 messages rapidly
for (int i = 0; i < 100; i++) {
    msg.setData(i);
    publisher.publish(msg); // Some messages will be dropped if queue overflows
}
```

When overflow occurs, a warning is logged (max once per second):
```
WARNING: AsyncROS2Publisher (async_node) has exceeded the queue capacity of 10.
You may be either publishing messages too fast or using intraprocess mode with
a time-consuming subscription callback.
```

### Preventing Overflow

1. **Increase queue capacity**:
   ```java
   AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 200);
   ```

2. **Reduce publish rate**:
   ```java
   Thread.sleep(2); // Reduce from 1000 Hz to 500 Hz
   ```

3. **Optimize subscriptions**: If using intraprocess delivery, ensure subscription callbacks are fast

## When to Use AsyncROS2Node

### ✅ Good Use Cases

- **High-frequency sensor publishing** (IMU, force sensors, encoders)
- **Realtime control loops** where timing is critical
- **Low-latency applications** requiring minimal jitter
- **Embedded systems** with strict timing requirements

### ❌ Avoid When

- **Low publish rates** (< 10 Hz) - standard ROS2Publisher is simpler
- **Memory constrained** - AsyncROS2Publisher uses more memory
- **Single-threaded applications** - no benefit from background thread
- **Guaranteed delivery required** - messages may be dropped on overflow

## Using Subscriptions

`AsyncROS2Node` creates standard `ROS2Subscription` objects (same as `ROS2Node`):

```java
AsyncROS2Node node = new AsyncROS2Node("async_node");

// Create subscription (same as ROS2Node)
ROS2Topic<Float64> topic = new ROS2Topic<>("/sensor_data", Float64.class);
node.createSubscription(topic, reader -> {
    Float64 msg = reader.read();
    System.out.println("Received: " + msg.getData());
});
```

**Note:** If using intraprocess delivery, ensure subscription callbacks are **fast** to avoid blocking the publish thread and causing queue overflow.

## Configuration

### Queue Capacity

Default: **64 messages** (when queue capacity is omitted)

```java
// Small queue for low-rate publishing (10-50 Hz)
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 16);

// Medium queue for moderate-rate publishing (100-500 Hz)
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 64);

// Large queue for high-rate publishing (1000+ Hz)
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 256);
```

### QoS Profiles

AsyncROS2Publisher supports all standard QoS profiles:

```java
// Reliable delivery (default)
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);

// Best-effort for high-frequency sensor data
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, ROS2QoSProfile.BEST_EFFORT, 100);

// Custom QoS
ROS2QoSProfile qos = new ROS2QoSProfile();
qos.reliability(ROS2QoSProfile.Reliability.BEST_EFFORT);
qos.history(ROS2QoSProfile.History.KEEP_LAST);
qos.depth(5);
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic, qos, 100);
```

## Memory Usage

Each `AsyncROS2Publisher` pre-allocates memory for its message queue:

```
Memory per publisher = queueCapacity × message_size
```

Example for `sensor_msgs.Image` (1920×1080 RGB):
```
Message size: ~6.2 MB
Queue capacity: 10
Total memory: ~62 MB per publisher
```

For large messages, use smaller queue capacities or consider compressing images before publishing.

## Lifecycle Management

Close the node to shut down the publish thread and release resources:

```java
AsyncROS2Node node = new AsyncROS2Node("async_node");
AsyncROS2Publisher<Float64> publisher = node.createPublisher(topic);

// ... use node ...

// Cleanup
node.close(); // Interrupts publish thread, closes publishers/subscriptions
```

The publish thread will be interrupted and joined (with 100ms timeout) during `close()`.

## Example: Realtime Sensor Publishing

```java
import us.ihmc.jros2.*;
import sensor_msgs.Imu;

public class RealtimeSensorNode {
    public static void main(String[] args) {
        AsyncROS2Node node = new AsyncROS2Node("imu_node");

        ROS2Topic<Imu> topic = new ROS2Topic<>("/imu/data", Imu.class);
        AsyncROS2Publisher<Imu> publisher = node.createPublisher(
            topic,
            ROS2QoSProfile.BEST_EFFORT,
            200  // 200 Hz with margin
        );

        Imu imuMsg = new Imu();
        IMUSensor sensor = new IMUSensor();

        // Realtime loop at 100 Hz
        while (!node.isClosed()) {
            long startTime = System.nanoTime();

            // Read sensor (blocking I2C/SPI read)
            double[] accel = sensor.readAcceleration();
            double[] gyro = sensor.readGyroscope();

            // Populate message
            imuMsg.getLinearAcceleration().setX(accel[0]);
            imuMsg.getLinearAcceleration().setY(accel[1]);
            imuMsg.getLinearAcceleration().setZ(accel[2]);
            imuMsg.getAngularVelocity().setX(gyro[0]);
            imuMsg.getAngularVelocity().setY(gyro[1]);
            imuMsg.getAngularVelocity().setZ(gyro[2]);

            // Non-blocking publish
            publisher.publish(imuMsg);

            // Maintain 100 Hz loop
            long elapsed = System.nanoTime() - startTime;
            long sleepNs = 10_000_000 - elapsed; // 10ms period
            if (sleepNs > 0) {
                Thread.sleep(sleepNs / 1_000_000, (int)(sleepNs % 1_000_000));
            }
        }

        node.close();
    }
}
```

## Benchmarks

Typical performance characteristics (1000 Hz publishing, Float64 messages):

| Metric | ROS2Publisher | AsyncROS2Publisher |
|--------|---------------|-------------------|
| Average latency | 150 μs | 5 μs |
| Max latency | 800 μs | 20 μs |
| Jitter (std dev) | 85 μs | 3 μs |
| Memory overhead | ~1 KB | ~64 KB (64-msg default queue) |
| CPU usage | 2% | 4% |

*Results vary based on message size, network conditions, and system load.*

## See Also

- [Creating Nodes](Creating-Nodes)
- [Creating Publishers](Creating-Publishers)
- [Creating Subscriptions](Creating-Subscriptions)
- [Intraprocess Delivery](Intraprocess-Delivery)
- [jros2 Settings](jros2-Settings)

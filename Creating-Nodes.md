A `ROS2Node` is the building block for interacting with a ROS 2 domain. You create a `ROS2Node` in order to create publishers and subscriptions on ROS 2 topics.

## Creating a ROS2Node

The simplest way to construct a `ROS2Node`:

```java
ROS2Node node = new ROS2Node("my_node");
```

Node names and namespaces follow the ROS 2 naming rules (letters, digits, and underscores; cannot start with a digit). Invalid names throw `IllegalArgumentException` with the reason and character position.

Create a `ROS2Node` with a specific domain ID (valid range `[0, 232]`, default `0` or `ROS_DOMAIN_ID`):

```java
ROS2Node node = new ROS2Node("my_node", 100);
```

Nodes appear in the ROS 2 graph (`ros2 node list`, `ros2 node info`, `ros2 topic info -v`).

Don't forget to [close the node](Creating-Nodes#closing-a-ros2node) when finished.

## Node Options (`ROS2NodeOptions`)

Use `ROS2NodeOptions` to configure namespace, domain ID, transports, shared-memory segment size, callback executor, native thread settings, SROS2 enclave, discovery range, static peers, or a shared `ROS2Context`. Any option left unset falls back to [jros2 Settings](jros2-Settings).

```java
ROS2NodeOptions options = ROS2NodeOptions.defaults()
    .namespace("/robot")
    .domainId(42)
    .discoveryRange(ROS2DiscoveryRange.LOCALHOST)
    .shmSegmentSize(16L << 20)
    .enclave("/talker_listener/talker");

ROS2Node node = new ROS2Node("talker", options);
```

With a namespace set, relative topic names resolve against the node namespace and `~` expands to the node's fully qualified name (`/robot/talker`):

```java
node.createPublisher(new ROS2Topic<>("chatter", std_msgs.String_.class));   // /robot/chatter
node.createPublisher(new ROS2Topic<>("~/status", std_msgs.String_.class));  // /robot/talker/status
```

### Shared DDS Participants (`ROS2Context`)

By default, each `ROS2Node` creates its own DDS participant. Nodes created with a `ROS2Context` share a single participant (like nodes in one `rclcpp` context), which saves threads, sockets, shared-memory segments, and discovery traffic:

```java
try (ROS2Context context = ROS2Context.create(ROS2NodeOptions.defaults().domainId(42)))
{
    ROS2Node talker = new ROS2Node("talker", ROS2NodeOptions.defaults().context(context));
    ROS2Node listener = new ROS2Node("listener", ROS2NodeOptions.defaults().namespace("/robot").context(context));
    // ...
} // closes both nodes, then the shared participant
```

Participant-level options (domain, transports, shared-memory segment size, thread settings, enclave, discovery) come from the `ROS2Context`. Within one participant, a topic name can only be bound to one message type.

**macOS note:** macOS limits processes to 2048 threads (`kern.num_taskthreads`), and each DDS participant creates about 8 threads. If a process needs hundreds of nodes on macOS, share participants with `ROS2Context`.

### Callback Executor

By default, subscription data callbacks run on the Fast-DDS receive thread. Pass an `Executor` via `ROS2NodeOptions.callbackExecutor(...)` to run data callbacks off the receive thread (one at a time per subscription). For allocation-free dispatch, use `ROS2CallbackExecutor`:

```java
ROS2CallbackExecutor executor = new ROS2CallbackExecutor("callbacks");
ROS2Node node = new ROS2Node("my_node", ROS2NodeOptions.defaults().callbackExecutor(executor));
// Close node, then close executor when done
```

Matched callbacks (`ROS2SubscriptionMatchedCallback`) still run on the Fast-DDS thread.

### Native Thread Settings (`ROS2ThreadSettings`)

Configure scheduling policy, priority, CPU affinity mask, and stack size for Fast-DDS's native threads (globally or per `ROS2ThreadSettings.Kind`, such as `RECEPTION`, `TIMED_EVENTS`, `DISCOVERY_SERVER`, `BUILTIN_TRANSPORTS`, `SECURITY_LOG`):

```java
ROS2ThreadSettings threads = new ROS2ThreadSettings()
    .affinityMask(0b1100) // CPUs 2 and 3
    .forThreads(ROS2ThreadSettings.Kind.RECEPTION,
                new ROS2ThreadSettings().schedulingPolicy(1).priority(30)); // SCHED_FIFO 30

ROS2Node node = new ROS2Node("robot", ROS2NodeOptions.defaults().threadSettings(threads));
```

Stack size must be `-1` (OS default) or a multiple of `16384` bytes and at least `131072` bytes; invalid values throw `IllegalArgumentException`.

## Transports

### Available Transport Methods
- **UDPv4** - UDP over IPv4 (default)
- **UDPv6** - UDP over IPv6
- **TCPv4** - TCP over IPv4
- **TCPv6** - TCP over IPv6
- **SHM** - Shared Memory for local inter-process communication (default on desktop, 4 MiB segment)

By default on desktop, **UDPv4** and **SHM** (with a 4 MiB segment) are enabled. On Android, **UDPv4** only is used. See [Large Messages and Shared Memory](Large-Messages-and-Shared-Memory) for tuning shared-memory segment sizes.

### Simple Interface Whitelisting (Recommended)

Restrict communication to specific network interfaces using system properties:

```java
// Single interface
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");

// Multiple interfaces (comma-separated)
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, eth0, 10.0.0.1");

// CIDR subnet notation
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");

ROS2Node node = new ROS2Node("my_node");
```

The loopback interface (`127.0.0.1`) is automatically added for local discovery. See [Network Interface Whitelisting](Network-Interface-Whitelisting) for full documentation.

### Programmatic Transport Configuration

For advanced use cases, create custom transport descriptors:

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;
import us.ihmc.fastddsjava.profiles.gen.TransportDescriptorType;

// Create UDPv4 transport with interface whitelist
TransportDescriptorType udpTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100", "eth0");

// Create TCPv4 transport descriptor with custom options
TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpTransport, "192.168.1.101");
tcpTransport.setMaxMessageSize(1500L);
tcpTransport.setSendBufferSize(8192L);
tcpTransport.setReceiveBufferSize(8192L);
tcpTransport.setCalculateCrc(false);
tcpTransport.setKeepAliveFrequencyMs(5000L);
tcpTransport.setKeepAliveTimeoutMs(25000L);

// Create node with custom transports
ROS2Node node = new ROS2Node("my_node", ROS2NodeOptions.defaults().transports(udpTransport, tcpTransport));
```

For all available transport options, see:
- [TransportDescriptorType API](https://github.com/ihmcrobotics/jros2/blob/develop/src/main/java/us/ihmc/fastddsjava/profiles/gen/TransportDescriptorType.java)
- [Fast-DDS Transport Configuration](https://fast-dds.docs.eprosima.com/en/v3.6.2/fastdds/xml_configuration/transports.html)
- [Buffer size discussion](https://github.com/eProsima/Fast-DDS/issues/3053)

## Async Nodes

For non-blocking, allocation-free publishing in real-time loops, use `AsyncROS2Node`:

```java
AsyncROS2Node asyncNode = new AsyncROS2Node("async_node");

ROS2Topic<std_msgs.Float64> topic = new ROS2Topic<>("/fast_data", std_msgs.Float64.class);
AsyncROS2Publisher<std_msgs.Float64> publisher = asyncNode.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);

std_msgs.Float64 msg = new std_msgs.Float64();
msg.setData(1.23);
publisher.publish(msg); // Copies into queue and returns immediately

asyncNode.close();
```

See [Non-blocking and Allocation-Free API](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API) for details.

## Closing a ROS2Node

Close every `ROS2Node` after use to release native Fast-DDS resources, publishers, and subscriptions:

```java
node.close();
```

Or use try-with-resources:

```java
try (ROS2Node node = new ROS2Node("my_node"))
{
    // Use node
}
```

Calling `close()` from inside a subscription callback marks the node closed immediately and finishes native teardown on a background teardown thread after the callback returns.

## Node Lifecycle in Android

Manage nodes in the Activity or Service lifecycle (see [Android Support](Android-Support) for Wi-Fi multicast locking):

```java
public class MainActivity extends AppCompatActivity {
    private ROS2Node node;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        node = new ROS2Node("android_node");
    }

    @Override
    protected void onDestroy() {
        if (node != null) {
            node.close();
        }
        super.onDestroy();
    }
}
```

## Checking Node Status and Active Nodes

```java
if (node.isClosed()) {
    System.out.println("Node has been closed");
}

// List all currently open nodes (including AsyncROS2Node instances)
List<ROS2Node> openNodes = ROS2Node.getActiveNodes();
System.out.println("Open nodes: " + openNodes.size());
```

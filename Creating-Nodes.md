A `ROS2Node` represents a node in a ROS 2 domain. Use it to create [publishers](Creating-Publishers), [subscriptions](Creating-Subscriptions), [services](Services), [parameters](Parameters), and [actions](Actions).

## Creating a ROS2Node

```java
ROS2Node node = new ROS2Node("my_node");
```

Node names and namespaces follow the ROS 2 naming rules (letters, digits, and underscores; cannot start with a digit). Invalid names throw `IllegalArgumentException` with the reason and character position.

Create a `ROS2Node` with a specific domain ID (valid range `[0, 232]`, default `0` or `ROS_DOMAIN_ID`):

```java
ROS2Node node = new ROS2Node("my_node", 100);
```

Nodes and their endpoints appear in the ROS 2 graph (`ros2 node list`, `ros2 node info`, `ros2 topic`, `ros2 service`, `ros2 param`, `ros2 action`).

Always [close the node](Creating-Nodes#closing-a-ros2node) when finished.

## Node Options (`ROS2NodeOptions`)

Use `ROS2NodeOptions` to configure namespace, domain ID, transports, shared-memory segment size, callback executor, native thread settings, SROS2 enclave, discovery range, static peers, or a shared `ROS2Context`. Any unset option falls back to [jros2 Settings](jros2-Settings).

```java
ROS2NodeOptions options = ROS2NodeOptions.defaults()
    .namespace("/robot")
    .domainId(42)
    .discoveryRange(ROS2DiscoveryRange.LOCALHOST)
    .shmSegmentSize(16L << 20)
    .enclave("/talker_listener/talker");

ROS2Node node = new ROS2Node("talker", options);
```

With a namespace set, relative topic, service, and action names resolve against the node namespace and `~` expands to the node's fully qualified name (`/robot/talker`):

```java
node.createPublisher(new ROS2Topic<>("chatter", std_msgs.String_.class));   // /robot/chatter
node.createPublisher(new ROS2Topic<>("~/status", std_msgs.String_.class));  // /robot/talker/status
```

### Shared DDS Participants (`ROS2Context`)

By default, each `ROS2Node` creates its own DDS participant. Nodes created with a `ROS2Context` share one participant (like nodes in one `rclcpp` context), reducing threads, sockets, shared-memory segments, and discovery traffic:

```java
try (ROS2Context context = ROS2Context.create(ROS2NodeOptions.defaults().domainId(42)))
{
    ROS2Node talker = new ROS2Node("talker", ROS2NodeOptions.defaults().context(context));
    ROS2Node listener = new ROS2Node("listener", ROS2NodeOptions.defaults().namespace("/robot").context(context));
    // ...
} // closes both nodes, then the shared participant
```

Participant-level options (domain, transports, shared-memory segment size, thread settings, enclave, discovery) come from the `ROS2Context`. Within one participant, a topic name can only be bound to one message type.

**macOS note:** macOS limits processes to 2048 threads (`kern.num_taskthreads`), and each DDS participant creates about 8 threads. If a process needs many nodes on macOS, share participants with `ROS2Context`.

### Callback Executor

By default, subscription and service callbacks run on the Fast-DDS receive thread. Pass an `Executor` via `ROS2NodeOptions.callbackExecutor(...)` to run data callbacks off the receive thread (one at a time per subscription). For allocation-free dispatch, use `ROS2CallbackExecutor`:

```java
ROS2CallbackExecutor executor = new ROS2CallbackExecutor("callbacks");
ROS2Node node = new ROS2Node("my_node", ROS2NodeOptions.defaults().callbackExecutor(executor));
// Close node, then close executor when done
```

Matched callbacks (`ROS2SubscriptionMatchedCallback`) still run on the Fast-DDS thread.

### Native Thread Settings (`ROS2ThreadSettings`)

Configure scheduling policy, priority, CPU affinity mask, and stack size for Fast-DDS's native threads, either globally or per `ROS2ThreadSettings.Kind` (`RECEPTION`, `TIMED_EVENTS`, `BUILTIN_CONTROLLERS_SENDER`, `TYPELOOKUP_SERVICE`, `DISCOVERY_SERVER`, `SECURITY_LOG`):

```java
ROS2ThreadSettings threads = new ROS2ThreadSettings()
    .affinityMask(0b1100) // CPUs 2 and 3
    .forThreads(ROS2ThreadSettings.Kind.RECEPTION,
                new ROS2ThreadSettings().schedulingPolicy(1).priority(30)); // SCHED_FIFO 30

ROS2Node node = new ROS2Node("robot", ROS2NodeOptions.defaults().threadSettings(threads));
```

Stack size must be `-1` (OS default) or a multiple of `16384` bytes and at least `131072` bytes; invalid values throw `IllegalArgumentException`.

## Transports

Available transports:
- **UDPv4** - UDP over IPv4 (default)
- **UDPv6** - UDP over IPv6
- **TCPv4** - TCP over IPv4
- **TCPv6** - TCP over IPv6
- **SHM** - Shared Memory for local communication (default on desktop, 4 MiB segment)

By default on desktop, **UDPv4** and **SHM** (4 MiB segment) are enabled. On Android, **UDPv4** only is used. See [Large Messages and Shared Memory](Large-Messages-and-Shared-Memory) for SHM tuning.

To restrict UDPv4 traffic to specific interfaces, IPs, or CIDRs, set `fastdds.interface.whitelist` (see [Network Interface Whitelisting](Network-Interface-Whitelisting)).

### Custom Transport Descriptors

To customize buffer sizes, TCP, or per-transport options programmatically:

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;
import us.ihmc.fastddsjava.profiles.gen.TransportDescriptorType;

TransportDescriptorType udpTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100", "eth0");

TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpTransport, "192.168.1.101");
tcpTransport.setMaxMessageSize(1500L);
tcpTransport.setSendBufferSize(8192L);
tcpTransport.setReceiveBufferSize(8192L);
tcpTransport.setCalculateCrc(false);
tcpTransport.setKeepAliveFrequencyMs(5000L);
tcpTransport.setKeepAliveTimeoutMs(25000L);

ROS2Node node = new ROS2Node("my_node", ROS2NodeOptions.defaults().transports(udpTransport, tcpTransport));
```

References:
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

`AsyncROS2Node` also supports subscriptions, services, parameters, and actions. See [Non-blocking and Allocation-Free API](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API) for details.

## Closing a ROS2Node

Close every `ROS2Node` when done to release native Fast-DDS resources and all publishers, subscriptions, services, clients, parameters, and actions created on it:

```java
try (ROS2Node node = new ROS2Node("my_node"))
{
    // Use node
}
```

Calling `close()` from inside a subscription or service callback marks the node closed immediately and finishes native teardown on a background thread after the callback returns.

## Checking Node Status and Active Nodes

```java
if (node.isClosed())
{
    System.out.println("Node has been closed");
}

// List all currently open nodes (including AsyncROS2Node instances)
List<ROS2Node> openNodes = ROS2Node.getActiveNodes();
System.out.println("Open nodes: " + openNodes.size());
```

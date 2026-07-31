A ROS2Node is the building block for interacting with the ROS 2 network domain. You must create a ROS2Node in order to create publishers and subscriptions to ROS 2 topics.

## Creating a ROS2Node
The simplest way to construct a ROS2Node. The name does not have to follow any casing convention, however, snake case is typical.

```java
ROS2Node node = new ROS2Node("my_node");
```

Create a ROS2Node with a specific domain ID. The domain ID is used as a "channel" to segregate nodes on the same network. Nodes must have the same domain ID in order to communicate.

Valid domain ID range: [0, 232]. The default domain ID is 0.

```java
ROS2Node node = new ROS2Node("my_node", 100);
```

Don't forget to [close the node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes#closing-a-ros2node) after using it!

## Creating a ROS2Node (advanced)

### Transports
jros2 allows you to configure the network transport layer and restrict communication to specific network interfaces. This can be done programmatically when creating a ROS2Node or via system properties/configuration files.

#### Available transport methods
- **UDPv4** - UDP over IPv4 (default)
- **UDPv6** - UDP over IPv6
- **TCPv4** - TCP over IPv4
- **TCPv6** - TCP over IPv6
- **SHM** - Shared Memory for local inter-process communication (default)

By default, **UDPv4** and **SHM** are enabled.

#### Simple interface whitelisting (recommended)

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

**Supported formats:**
- IP addresses: `192.168.1.100`
- Interface names: `eth0`, `wlan0`, `lo`
- CIDR notation: `192.168.1.0/24` (automatically expanded)

The loopback interface (`127.0.0.1`) is automatically added for local discovery.

See [Network Interface Whitelisting](Network-Interface-Whitelisting.md) for comprehensive documentation.

#### Programmatic transport configuration

For advanced use cases, create custom transport descriptors:

```java
// Create UDPv4 transport with interface whitelist
TransportDescriptorType udpTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100", "eth0");

// Create TCP transport
TransportDescriptorType tcpTransport =
    TransportDescriptorTypeTools.createTCPv4Transport("192.168.1.101");

// Create node with custom transports
ROS2Node node = new ROS2Node("my_node", 0, udpTransport, tcpTransport);
```

### Transport configuration options

Customize buffer sizes, message size limits, and other transport settings:

```java
TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();

// Set max message size to default MTU size
tcpTransport.setMaxMessageSize(1500L);

// Configure buffer sizes
tcpTransport.setSendBufferSize(8192L);
tcpTransport.setReceiveBufferSize(8192L);

// TCP-specific options
tcpTransport.setCalculateCrc(false);
tcpTransport.setKeepAliveFrequencyMs(5000L);
tcpTransport.setKeepAliveTimeoutMs(25000L);

ROS2Node node = new ROS2Node("my_node", 0, tcpTransport);
```

For all available transport options, see:
- [TransportDescriptorType API](https://github.com/ihmcrobotics/jros2/blob/develop/src/main/java/us/ihmc/fastddsjava/profiles/gen/TransportDescriptorType.java)
- [Fast-DDS Transport Configuration](https://fast-dds.docs.eprosima.com/en/v3.6.2/fastdds/xml_configuration/transports.html)
- [Buffer size discussion](https://github.com/eProsima/Fast-DDS/issues/3053)

## Async Nodes

For high-performance, non-blocking publishing, use AsyncROS2Node:

```java
AsyncROS2Node asyncNode = new AsyncROS2Node("async_node");

// Create publisher with queue capacity
ROS2Topic<std_msgs.Float64> topic = new ROS2Topic<>("/fast_data", std_msgs.Float64.class);
AsyncROS2Publisher<std_msgs.Float64> publisher = asyncNode.createPublisher(topic, ROS2QoSProfile.DEFAULT, 100);

// Non-blocking publish
std_msgs.Float64 msg = new std_msgs.Float64();
msg.setData(1.23);
publisher.publish(msg); // Returns immediately

asyncNode.close();
```

See [Non-blocking and Allocation-Free API](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API) for more details.

## Closing a ROS2Node
The ROS2Node class needs to be closed after use, just like Java Socket, InputStream, and OutputStream classes. Closing the node will release all resources held by the object, including all publishers and subscriptions created by the node. Only close the node once you have finished using the publishers/subscriptions created using the node and do not need to create more publishers/subscriptions.

To close a node, simply call the close method.

```java
node.close();
```

Or, instantiate the node in a try-with-resources statement so the node gets closed automatically at the end of the statement.

```java
try (ROS2Node node = new ROS2Node("my_node"))
{
    // Do stuff with the node
}

// Node will be closed here
```

## Node Lifecycle in Android

In Android applications, manage nodes in the Activity or Service lifecycle:

```java
public class MainActivity extends AppCompatActivity {
    private ROS2Node node;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        node = new ROS2Node("android_node");
        // Create publishers/subscriptions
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

## Checking Node Status

```java
if (node.isClosed()) {
    System.out.println("Node has been closed");
}
```

## Tracking Open Nodes (jros2 1.3.0+)

`ROS2Node.getActiveNodes()` returns all nodes that have been constructed and not yet closed (including `AsyncROS2Node` instances):

```java
List<ROS2Node> openNodes = ROS2Node.getActiveNodes();
System.out.println("Open nodes: " + openNodes.size());
```

## Platform Support

ROS2Node works identically across all supported platforms:
- Linux (x86_64, arm64, armhf)
- Windows (x86_64, ARM64)
- macOS (Intel and Apple Silicon)
- Android (arm64-v8a, armeabi-v7a, x86_64)

No platform-specific code is needed - the same Java code works everywhere.

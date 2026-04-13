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
jros2 allows you to change the "transport" method and whitelist which network interfaces (by address or interface name) are used for communication. This can be done programmatically when creating a ROS2Node or by jros2.properties file configuration.

#### Available transport methods
- UDPv4
- UDPv6
- TCPv4
- TCPv6
- SHM (shared memory)

By default, **UDPv4** and **SHM** are enabled.

Create a ROS2Node with specific transport methods:

```java
TransportDescriptorType udpTransport = TransportDescriptorTypeTools.createUDPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(udpTransport, "192.168.1.100"); // Only allow UDP communication on this interface

TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpTransport, "192.168.1.101"); // Only allow TCP communication on this interface

ROS2Node node = new ROS2Node("my_node", 0, udpTransport, tcpTransport);
```

### Buffer sizes & other options
It is also possible to adjust buffer sizes, the max message size, keep-alive, TCP CRC, and more using the [TransportDescriptorType](https://github.com/ihmcrobotics/jros2/blob/develop/src/main/java/us/ihmc/fastddsjava/profiles/gen/TransportDescriptorType.java).

```java
TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
tcpTransport.setMaxMessageSize(1500L); // Set max message size to default MTU size
tcpTransport.setCalculateCrc(false); // TCP only
```

For more information on the options available, refer to the Fast-DDS documentation [here](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/xml_configuration/transports.html).

[Useful discussion](https://github.com/eProsima/Fast-DDS/issues/3053) on buffer sizes and maxMessageSize.

## Async Nodes

For high-performance, non-blocking publishing, use AsyncROS2Node:

```java
AsyncROS2Node asyncNode = new AsyncROS2Node("async_node");

// Create publisher with queue capacity
ROS2Topic<std_msgs.Float64> topic = new ROS2Topic<>("/fast_data", std_msgs.Float64.class);
AsyncROS2Publisher<std_msgs.Float64> publisher = asyncNode.createPublisher(topic, 100); // Queue capacity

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

## Platform Support

ROS2Node works identically across all supported platforms:
- Linux (x86_64, arm64, armhf)
- Windows (x86_64)
- macOS (Intel and Apple Silicon)
- Android (arm64-v8a, x86_64)

No platform-specific code is needed - the same Java code works everywhere.

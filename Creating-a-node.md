A ROS2Node is the building block for interacting with the ROS 2 network domain. You must create a ROS2Node in order to create publishers and subscriptions to ROS 2 topics.

### Creating a ROS2Node
The simplest way to construct a ROS2Node. The name does not have to follow any casing convention, however, snake case is typical.
```
ROS2Node node = new ROS2Node("my_node");
```
Create a ROS2Node with a specific domain ID. The domain ID is used as a "channel" to segregate nodes on the same network. Nodes must have the same domain ID in order to communicate.

Valid domain ID range: [0, 232]. The default domain ID is 0.
```
ROS2Node node = new ROS2Node("my_node", 100);
```

### Creating a ROS2Node (advanced)
jros2 allows you to change the "transport" method and whitelist which network interface (by address or interface name) is used for communication. This can be done programmatically when creating a ROS2Node or by jros2.properties file configuration.

### Available transport methods
- UDPv4
- UDPv6
- TCPv4
- TCPv6
- SHM (shared memory)

By default, **UDPv4** and **SHM** are enabled.

Create a ROS2Node with specific transport methods:
```
TransportDescriptorType udpTransport = TransportDescriptorTypeTools.createUDPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(udpTransport, "192.168.1.100"); // Only allow UDP communication on the network interface that has this address

TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpTransport, "192.168.1.101"); // Only allow TCP communication on the network interface that has this address

ROS2Node node = new ROS2Node("my_node", 0, udpTransport, tcpTransport);
```
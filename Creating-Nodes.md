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

#### Transports
jros2 allows you to change the "transport" method and whitelist which network interfaces (by address or interface name) are used for communication. This can be done programmatically when creating a ROS2Node or by jros2.properties file configuration.

##### Available transport methods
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

#### Buffer sizes & other
It is also possible to adjust buffer sizes, the max message size, keep-alive, TCP crc, and more using the [TransportDescriptorType](https://github.com/ihmcrobotics/jros2/blob/develop/src/main/java/us/ihmc/fastddsjava/profiles/gen/TransportDescriptorType.java).

```
TransportDescriptorType tcpTransport = TransportDescriptorTypeTools.createTCPv4Descriptor();
tcpTransport.setMaxMessageSize(1500L); // Set max message size to default MTU size
tcpTransport.setCalculateCrc(false); // TCP only
```

For more information on the options available, refer to the Fast-DDS documentation [here](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/xml_configuration/transports.html).

[Useful discussion](https://github.com/eProsima/Fast-DDS/issues/3053) on buffer sizes and maxMessageSize.
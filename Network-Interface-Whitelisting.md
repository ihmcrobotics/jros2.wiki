# Network Interface Whitelisting

Network interface whitelisting allows you to restrict ROS 2 communication to specific network interfaces or IP addresses. This is particularly useful in multi-network environments, for security purposes, or when testing with isolated networks.

## Overview

By default, jros2 uses Fast-DDS's builtin transports (UDPv4 and SHM) which communicate on all available network interfaces. Interface whitelisting lets you control exactly which interfaces are used for communication.

**Use cases:**
- **Multi-network systems**: Prevent ROS 2 traffic from reaching unintended networks
- **Security**: Limit communication to trusted networks only
- **Testing**: Isolate test environments from production networks
- **Performance**: Reduce unnecessary network traffic on unused interfaces
- **Docker/Containers**: Control which container networks are used

## Configuration Methods

### System Property (Recommended)

The simplest way to configure interface whitelisting:

```java
// Single interface
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");

// Multiple interfaces (comma-separated)
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, eth0, 10.0.0.1");

// CIDR subnet notation
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");
```

### Properties File

Add to `jros2.properties`:

```properties
fastdds.interface.whitelist=192.168.1.100, eth0
```

### Programmatic Configuration

For advanced use cases, configure transports programmatically:

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorType;
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;

// Create UDPv4 transport with whitelist
TransportDescriptorType udpTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100", "eth0");

// Create node with custom transport
ROS2Node node = new ROS2Node("my_node", 0, udpTransport);
```

## Supported Formats

### IP Addresses

Whitelist specific IP addresses:

```java
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
```

This restricts communication to only the interface with IP address `192.168.1.100`.

### Interface Names

Whitelist by interface name:

```java
System.setProperty("fastdds.interface.whitelist", "eth0");
```

Common interface names:
- Linux: `eth0`, `eth1`, `wlan0`, `docker0`, `br0`, `lo`
- macOS: `en0`, `en1`, `lo0`
- Windows: Network adapter names (use IP addresses for consistency)

### CIDR Notation

Whitelist entire subnets using CIDR notation:

```java
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");
```

The CIDR range is automatically expanded to find all local interfaces within that subnet. For example, if your machine has interface `192.168.1.50`, it will be included.

**Valid CIDR examples:**
- `192.168.1.0/24` - Matches 192.168.1.0 through 192.168.1.255
- `10.0.0.0/16` - Matches 10.0.0.0 through 10.0.255.255
- `172.16.0.0/12` - Matches 172.16.0.0 through 172.31.255.255

### Mixed Formats

Combine multiple formats (comma-separated):

```java
System.setProperty("fastdds.interface.whitelist",
    "192.168.1.100, eth0, 10.0.0.0/24, wlan0");
```

## Automatic Loopback Addition

**Important**: The loopback interface (`127.0.0.1`) is automatically added to the whitelist to enable local discovery and intra-machine communication. You don't need to explicitly include it.

```java
// These are equivalent:
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, 127.0.0.1");
```

This ensures that:
- Local publishers and subscribers can communicate
- Fast-DDS discovery works correctly
- Testing on localhost always works

## How It Works

When you set an interface whitelist:

1. **CIDR Expansion**: Any CIDR ranges are expanded to find matching local interfaces
2. **Loopback Addition**: `127.0.0.1` is automatically added if not present
3. **Transport Creation**: jros2 creates separate transport descriptors for each whitelisted interface
4. **Builtin Transports Disabled**: The default builtin transports are disabled and replaced with your custom configuration

Under the hood, jros2 translates your whitelist into Fast-DDS XML transport descriptors:

```xml
<transport_descriptors>
  <transport_descriptor>
    <transport_id>transport_0</transport_id>
    <type>UDPv4</type>
    <interfaceWhiteList>
      <address>192.168.1.100</address>
    </interfaceWhiteList>
  </transport_descriptor>
  <transport_descriptor>
    <transport_id>transport_1</transport_id>
    <type>UDPv4</type>
    <interfaceWhiteList>
      <address>127.0.0.1</address>
    </interfaceWhiteList>
  </transport_descriptor>
  <transport_descriptor>
    <transport_id>transport_2</transport_id>
    <type>SHM</type>
  </transport_descriptor>
</transport_descriptors>
```

## Examples

### Example 1: Restrict to Single Network

Only communicate on the `192.168.1.0/24` network:

```java
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");
ROS2Node node = new ROS2Node("isolated_node");
```

### Example 2: Docker Container Networking

Communicate only on Docker's default bridge network:

```java
// Docker typically uses 172.17.0.0/16
System.setProperty("fastdds.interface.whitelist", "172.17.0.0/16");
ROS2Node node = new ROS2Node("docker_node");
```

### Example 3: Multi-Network with Specific Interfaces

Allow communication on two specific networks:

```java
System.setProperty("fastdds.interface.whitelist",
    "192.168.1.100, 10.0.0.50");
ROS2Node node = new ROS2Node("multi_network_node");
```

### Example 4: Testing with Localhost Only

Restrict to localhost for testing:

```java
// Note: 127.0.0.1 is automatically included, but we can be explicit
System.setProperty("fastdds.interface.whitelist", "lo");
ROS2Node node = new ROS2Node("test_node");
```

### Example 5: Programmatic Per-Node Configuration

Different nodes with different whitelists:

```java
// Publisher on external network
TransportDescriptorType pubTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100");
ROS2Node publisher = new ROS2Node("publisher", 0, pubTransport);

// Subscriber on internal network
TransportDescriptorType subTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("10.0.0.50");
ROS2Node subscriber = new ROS2Node("subscriber", 0, subTransport);
```

## Advanced: Custom Transport Configuration

For maximum control, create custom transport descriptors:

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorType;
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;

// Create UDPv4 with specific settings
TransportDescriptorType udpv4 = TransportDescriptorTypeTools.createUDPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(udpv4, "192.168.1.100", "eth0");
udpv4.setMaxMessageSize(16384L);
udpv4.setSendBufferSize(8192L);
udpv4.setReceiveBufferSize(8192L);

// Create TCPv4 with whitelist
TransportDescriptorType tcpv4 = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpv4, "10.0.0.50");

// Create SHM for local communication
TransportDescriptorType shm = TransportDescriptorTypeTools.createSHMTransport();

// Create node with all custom transports
ROS2Node node = new ROS2Node("advanced_node", 0, udpv4, tcpv4, shm);
```

## Verification

### Check Active Configuration

When a node is created, jros2 prints the active transport configuration:

```
Created ROS2Node: my_node
DomainID: 0 (Specified by: System Property)
Using custom transports:
    UDPv4: on 192.168.1.100
    UDPv4: on 127.0.0.1
    SHM: local only
```

### Disable Node Printout

If you want to suppress this output:

```java
System.setProperty("jros2.node.printout", "false");
```

### Verify Communication

Test that nodes can communicate:

```java
// Publisher
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
ROS2Node pubNode = new ROS2Node("publisher");
ROS2Publisher<std_msgs.String> pub = pubNode.createPublisher(
    new ROS2Topic<>("/test", std_msgs.String.class));

// Subscriber (in another process with same whitelist)
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
ROS2Node subNode = new ROS2Node("subscriber");
ROS2Subscription<std_msgs.String> sub = subNode.createSubscription(
    new ROS2Topic<>("/test", std_msgs.String.class),
    msg -> System.out.println("Received: " + msg.getData()));

// Publish test message
std_msgs.String msg = new std_msgs.String();
msg.setData("Hello through whitelisted interface!");
pub.publish(msg);
```

## Troubleshooting

### No Communication Between Nodes

**Problem**: Nodes on different machines cannot communicate

**Solutions**:
1. Verify both nodes use the same whitelist configuration
2. Check that the whitelisted interfaces are on the same network
3. Ensure firewall rules allow UDP traffic on port 7400-7500
4. Verify network connectivity with `ping`

```java
// Both machines must whitelist interfaces on the same network
// Machine A: 192.168.1.10
System.setProperty("fastdds.interface.whitelist", "192.168.1.10");

// Machine B: 192.168.1.20
System.setProperty("fastdds.interface.whitelist", "192.168.1.20");
```

### CIDR Expansion Results in Empty List

**Problem**: CIDR notation doesn't match any local interfaces

```
IllegalArgumentException: Interface whitelist expansion resulted in no entries
```

**Solution**: Verify the CIDR range includes your machine's actual IP address:

```bash
# Check your machine's IP addresses
ip addr show  # Linux
ifconfig      # macOS

# Use the correct subnet
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");  # Correct
# Not: 10.0.0.0/24 if your machine is on 192.168.1.x
```

### Invalid CIDR Notation

**Problem**: Malformed CIDR syntax

```
IllegalArgumentException: Invalid CIDR notation
```

**Solution**: Use proper CIDR format `<network>/<prefix>`:

```java
// Correct
"192.168.1.0/24"
"10.0.0.0/16"
"172.16.0.0/12"

// Incorrect
"192.168.1.0/999"  // Prefix too large
"not.a.cidr/24"    // Invalid IP
"192.168.1.0"      // Missing prefix (use as plain IP instead)
```

### Communication Only Works Locally

**Problem**: Publishers and subscribers work on the same machine but not across machines

**Cause**: The whitelist may be limiting communication to loopback only

**Solution**: Ensure you're whitelisting the correct external network interface:

```java
// Wrong - only allows localhost
System.setProperty("fastdds.interface.whitelist", "lo");

// Correct - allows network communication
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
```

### Windows Interface Names

**Problem**: Interface names don't work consistently on Windows

**Solution**: Use IP addresses instead of interface names on Windows:

```java
// Linux/macOS: Interface names work well
System.setProperty("fastdds.interface.whitelist", "eth0");

// Windows: Use IP addresses
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
```

## Docker Integration Testing

The jros2 repository includes Docker-based integration tests for interface whitelisting. See [`src/test/docker/`](https://github.com/ihmcrobotics/jros2/tree/develop/src/test/docker) for:

- Automated tests with publisher/subscriber in separate containers
- Network isolation verification
- Whitelist validation across different network configurations

Run the tests:

```bash
cd src/test/docker
./test-interface-whitelist.sh
```

## Performance Considerations

- **Minimal Overhead**: Interface whitelisting has negligible performance impact
- **Transport Caching**: Identical transport configurations are cached and reused
- **Discovery Time**: May increase slightly with multiple whitelisted interfaces
- **Memory**: Each transport descriptor uses ~1-2 KB of memory

## Related Settings

- [jros2 Settings](jros2-Settings.md) - Complete settings reference
- [Creating Nodes](Creating-Nodes.md#transports) - Transport configuration basics
- [Intraprocess Delivery](Intraprocess-Delivery.md) - Zero-copy local communication

## Further Reading

- [Fast-DDS Interface Whitelist Documentation](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/transport/whitelist.html)
- [Fast-DDS Transport Configuration](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/xml_configuration/transports.html)
- [ROS 2 DDS Tuning Guide](https://docs.ros.org/en/humble/How-To-Guides/DDS-tuning.html)

# Network Interface Whitelisting

Network interface whitelisting restricts ROS 2 communication to specific network interfaces or IP addresses. This is useful in multi-network environments, for isolating networks, or in Docker containers.

For ROS 2-style host discovery controls (`LOCALHOST`, `SUBNET`, `OFF`, static peers), see `ROS_AUTOMATIC_DISCOVERY_RANGE` and `ROS_STATIC_PEERS` in [jros2 Settings](jros2-Settings).

## Overview

By default on desktop, jros2 uses UDPv4 (on all available interfaces) and shared memory (4 MiB segment). On Android, jros2 uses UDPv4 only. Interface whitelisting lets you restrict UDPv4 traffic to specific interfaces.

## Configuration Methods

### System Property (Recommended)

```java
// Single interface
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");

// Multiple interfaces (comma-separated)
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, eth0, 10.0.0.1");

// CIDR subnet notation
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");
```

### Environment Variable

```bash
export FASTDDS_INTERFACE_WHITELIST="192.168.1.100, eth0"
```

### Properties File (`jros2.properties`)

```properties
jros2.fastdds.interface.whitelist=192.168.1.100, eth0
```

### Programmatic Configuration

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;
import us.ihmc.fastddsjava.profiles.gen.TransportDescriptorType;

// Create UDPv4 transport with whitelist
TransportDescriptorType udpTransport =
    TransportDescriptorTypeTools.createUDPv4Transport("192.168.1.100", "eth0");

// Create node with custom transport
ROS2Node node = new ROS2Node("my_node", 0, udpTransport);
```

## Supported Formats

- **IPv4 addresses**: `192.168.1.100`
- **Interface names**: `eth0`, `wlan0`, `lo` (Linux); `en0`, `lo0` (macOS). On Windows, prefer IP addresses over adapter names.
- **IPv4 CIDR notation**: `192.168.1.0/24`, `10.0.0.0/16`, `172.16.0.0/12` (expanded to all matching local IPv4 interfaces; IPv6 CIDR is not supported).
- **Mixed comma-separated list**: `"192.168.1.100, eth0, 10.0.0.0/24"`

## Automatic Loopback Addition

The loopback address (`127.0.0.1`) is automatically included in the whitelist so local discovery and same-machine communication continue to work:

```java
// These are equivalent:
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, 127.0.0.1");
```

## Advanced: Custom Transport Descriptors

```java
import us.ihmc.fastddsjava.profiles.TransportDescriptorTypeTools;
import us.ihmc.fastddsjava.profiles.gen.TransportDescriptorType;

// UDPv4 with custom whitelist and buffer sizes
TransportDescriptorType udpv4 = TransportDescriptorTypeTools.createUDPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(udpv4, "192.168.1.100", "eth0");
udpv4.setMaxMessageSize(16384L);
udpv4.setSendBufferSize(8192L);
udpv4.setReceiveBufferSize(8192L);

// TCPv4 with whitelist
TransportDescriptorType tcpv4 = TransportDescriptorTypeTools.createTCPv4Descriptor();
TransportDescriptorTypeTools.setInterfacesWhitelist(tcpv4, "10.0.0.50");

// SHM for local communication
TransportDescriptorType shm = TransportDescriptorTypeTools.createSHMTransport();

ROS2Node node = new ROS2Node("advanced_node", ROS2NodeOptions.defaults().transports(udpv4, tcpv4, shm));
```

## Verification

When a participant is created, jros2 logs the active transport configuration (set `-Djros2.node.printout=false` to suppress it).

## Troubleshooting

- **Nodes on different hosts cannot communicate**: ensure both hosts whitelist interfaces on the same reachable subnet and allow UDP ports 7400-7500 through firewalls.
- **CIDR expansion returns no interfaces**: verify the local machine actually has an address inside that subnet (`ip addr show` on Linux, `ifconfig` on macOS, `ipconfig` on Windows).
- **Invalid CIDR notation**: use `<ipv4>/<0-32>`, e.g. `192.168.1.0/24`.
- **Docker integration tests**: run `./gradlew testInterfaceWhitelistDocker` (Linux) or `src/test/docker/test-interface-whitelist.sh`.

## Related Pages

- [jros2 Settings](jros2-Settings)
- [Creating Nodes](Creating-Nodes)
- [Large Messages and Shared Memory](Large-Messages-and-Shared-Memory)
- [Intraprocess Delivery](Intraprocess-Delivery)

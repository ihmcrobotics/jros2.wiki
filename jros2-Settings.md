Configure ROS 2, discovery, shared-memory, SROS2, and native-loader settings programmatically, via system properties, via environment variables, or via `jros2.properties`.

## Configuration Priority

Settings are resolved in this order (first match wins):

1. **Programmatic options** (`ROS2NodeOptions` or constructor arguments like `new ROS2Node(name, domainId)`)
2. **Java system properties** (e.g. `-Dros.domain.id=42`)
3. **Environment variables** (e.g. `ROS_DOMAIN_ID`)
4. **`jros2.properties` file** (first found in: working directory, classpath, or `~/.ihmc/jros2.properties`, which jros2 creates with defaults if no file exists)
5. **Defaults**

## All Available Settings

| Setting | System Property | Environment Variable | `jros2.properties` key | Default |
|---|---|---|---|---|
| Domain ID (`0` to `232`) | `ros.domain.id` | `ROS_DOMAIN_ID` | `jros2.ros.domain.id` | `0` |
| Intraprocess delivery | `fastdds.intraprocess.delivery` | `FASTDDS_INTRAPROCESS_DELIVERY` (fallback: `FASTDDS_INRAPROCESS_DELIVERY`) | `jros2.fastdds.intraprocess.delivery` | `false` (`true` when `GITHUB_ACTIONS` is set) |
| Interface whitelist (comma-separated IPs, interface names, or CIDRs) | `fastdds.interface.whitelist` | `FASTDDS_INTERFACE_WHITELIST` | `jros2.fastdds.interface.whitelist` | (none) |
| ROS 2 distro of peers | `ros.distro` | `ROS_DISTRO` | `jros2.ros.distro` | (unset) |
| ROS graph format (`AUTO`, `IRON_PLUS`, `HUMBLE`, `DUAL`, `OFF`) | `jros2.graph.compatibility` | `JROS2_GRAPH_COMPATIBILITY` | `jros2.graph.compatibility` | `AUTO` |
| Localhost only (deprecated in ROS 2; `1` enables) | `ros.localhost.only` | `ROS_LOCALHOST_ONLY` | `jros2.ros.localhost.only` | (unset) |
| Discovery range (`OFF`, `LOCALHOST`, `SUBNET`, `SYSTEM_DEFAULT`) | `ros.automatic.discovery.range` | `ROS_AUTOMATIC_DISCOVERY_RANGE` | `jros2.ros.automatic.discovery.range` | `SUBNET` |
| Static peers (`;` separated hostnames or IPv4 addresses) | `ros.static.peers` | `ROS_STATIC_PEERS` | `jros2.ros.static.peers` | (none) |
| Shared-memory segment size (bytes or suffix like `16M`; `0` = Fast-DDS default) | `jros2.shm.segment.size` | `JROS2_SHM_SEGMENT_SIZE` | `jros2.shm.segment.size` | `4M` |
| SROS2 enable (`true` to enable) | `ros.security.enable` | `ROS_SECURITY_ENABLE` | `jros2.ros.security.enable` | `false` |
| SROS2 strategy (`Enforce` or `Permissive`) | `ros.security.strategy` | `ROS_SECURITY_STRATEGY` | `jros2.ros.security.strategy` | `Permissive` |
| SROS2 keystore path | `ros.security.keystore` | `ROS_SECURITY_KEYSTORE` | `jros2.ros.security.keystore` | (none) |
| SROS2 enclave override | `ros.security.enclave.override` | `ROS_SECURITY_ENCLAVE_OVERRIDE` | `jros2.ros.security.enclave.override` | (none) |
| SROS2 security log file / publish / verbosity | `ros.security.log.file`, `ros.security.log.publish`, `ros.security.log.verbosity` | `ROS_SECURITY_LOG_FILE`, `ROS_SECURITY_LOG_PUBLISH`, `ROS_SECURITY_LOG_VERBOSITY` | `jros2.ros.security.log.*` | (unset) |
| SROS2 legacy algorithm names (`AUTO`, `true`, `false`) | `jros2.security.legacy.algorithms` | `JROS2_SECURITY_LEGACY_ALGORITHMS` | `jros2.security.legacy.algorithms` | `AUTO` |
| Node configuration printout on creation | `jros2.node.printout` | - | - | `true` |

## Native Library Loader Options

| Option | System Property | Environment Variable |
|---|---|---|
| Load native libraries directly from a directory (without copying) | `jros2.native.path` | `JROS2_NATIVE_PATH` |
| Base directory for extracted native libraries | `jros2.native.extract.dir` | `JROS2_NATIVE_EXTRACT_DIR` |
| Override detected platform directory (e.g. `linux-musl-arm64`) | `jros2.native.platform` | - |
| Force ABI v1 copying paths for pub/sub even with ABI v2/v3 natives | `jros2.native.forceAbiV1` | - |

By default, jros2 extracts the current platform's native libraries once to `<java.io.tmpdir>/jros2-natives-<user>/<platform>-<hash>/` and reuses that cache across runs (falling back to `~/.cache/jros2` if the temp directory is mounted `noexec`).

## ROS 2 Discovery Settings

jros2 follows `rcl`'s discovery rules:
- `ROS_LOCALHOST_ONLY=1` forces `LOCALHOST` and ignores `ROS_STATIC_PEERS`.
- An unrecognized `ROS_AUTOMATIC_DISCOVERY_RANGE` falls back to `LOCALHOST` with a warning.
- `ROS_STATIC_PEERS` entries are `;`-separated IPv4 addresses or hostnames (hostnames are resolved when creating the node; unresolvable names throw `IllegalArgumentException`). Static peers are ignored with `OFF` and `SYSTEM_DEFAULT`.
- `ROS2NodeOptions.discoveryRange(...)` and `ROS2NodeOptions.staticPeers(...)` override the global settings per node/context.

## ROS 2 Graph Compatibility

Humble and older use 24-byte GIDs in `ros_discovery_info`; Iron and newer use 16-byte GIDs:
- `AUTO` (default) chooses `HUMBLE` when `ROS_DISTRO` is `foxy`, `galactic`, or `humble`; `IRON_PLUS` when `iron`, `jazzy`, `kilted`, `lyrical`, or `rolling`; and `DUAL` (both formats) when unset.
- **Important for Foxy and Galactic:** always set `ROS_DISTRO=foxy` or `ROS_DISTRO=galactic` (or `JROS2_GRAPH_COMPATIBILITY=HUMBLE`), because 16-byte GIDs cause Foxy/Galactic Fast-DDS processes to abort.

## Domain ID Examples

```java
// 1. Node option or constructor (highest priority)
ROS2Node node = new ROS2Node("my_node", 42);

// 2. System property
System.setProperty("ros.domain.id", "42");
```

```bash
# 3. Environment variable
export ROS_DOMAIN_ID=42
java -jar myapp.jar
```

```properties
# 4. jros2.properties (working dir, classpath, or ~/.ihmc/jros2.properties)
jros2.ros.domain.id=42
jros2.fastdds.intraprocess.delivery=false
jros2.fastdds.interface.whitelist=192.168.1.100, eth0
```

## Android Configuration

On Android, environment variables are not used; configure settings via `System.setProperty(...)` before creating nodes (or via `ROS2NodeOptions`):

```java
System.setProperty("ros.domain.id", "42");
ROS2Node node = new ROS2Node("android_node");
```

## Reading Current Settings in Code

```java
jros2 config = jros2.get();
System.out.println("Domain ID: " + config.rosDomainId());
System.out.println("Intraprocess: " + config.intraprocessDelivery());

for (jros2Settings source : config.getSettingsSources())
{
    if (source.hasROSDomainId())
    {
        System.out.println("Domain ID from: " + source.getSourceName());
    }
}
```

## See Also

- [Intraprocess Delivery](Intraprocess-Delivery)
- [Network Interface Whitelisting](Network-Interface-Whitelisting)
- [Large Messages and Shared Memory](Large-Messages-and-Shared-Memory)
- [SROS2 Security](SROS2-Security)

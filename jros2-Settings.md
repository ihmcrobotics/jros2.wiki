# jros2 Settings

jros2 provides multiple ways to configure ROS 2 settings such as domain ID, without requiring environment variables or ROS 2 installation.

## Configuration Priority

Settings are loaded in this order (later sources override earlier ones):

1. Default values
2. Environment variables (`ROS_DOMAIN_ID`)
3. Properties file (`jros2.properties`)
4. System properties (`-Dfastdds.domain.id=...`)
5. Constructor parameters (highest priority)

## Domain ID Configuration

### Method 1: Constructor Parameter (Highest Priority)

```java
ROS2Node node = new ROS2Node("my_node", 42); // Domain ID 42
```

### Method 2: System Property

```bash
java -Dfastdds.domain.id=42 -jar myapp.jar
```

Or in code before creating nodes:

```java
System.setProperty("fastdds.domain.id", "42");
ROS2Node node = new ROS2Node("my_node");
```

### Method 3: Properties File

Create `jros2.properties` in your working directory or classpath:

```properties
fastdds.domain.id=42
```

### Method 4: Environment Variable

```bash
export ROS_DOMAIN_ID=42
java -jar myapp.jar
```

## Advanced Settings

### Intraprocess Delivery

Enable zero-copy message passing between publishers and subscriptions in the same process:

```java
System.setProperty("fastdds.intraprocess.delivery", "true");
```

Or in `jros2.properties`:
```properties
fastdds.intraprocess.delivery=true
```

See [Intraprocess Delivery](https://github.com/ihmcrobotics/jros2/wiki/Intraprocess-Delivery) for more details.

### Shared Memory Transport

Disable shared memory transport (enabled by default):

```java
System.setProperty("fastdds.shm.enabled", "false");
```

### Profile Name

Set a custom Fast-DDS XML profile:

```java
System.setProperty("fastdds.profile.name", "my_custom_profile");
```

### Interface Whitelist

Restrict ROS 2 communication to specific network interfaces or IP addresses. This is useful for:
- Multi-network environments
- Security (limiting communication to specific networks)
- Testing with isolated networks

```java
// Single interface
System.setProperty("fastdds.interface.whitelist", "192.168.1.100");

// Multiple interfaces (comma-separated)
System.setProperty("fastdds.interface.whitelist", "192.168.1.100, eth0, 10.0.0.1");

// CIDR notation for subnet ranges
System.setProperty("fastdds.interface.whitelist", "192.168.1.0/24");
```

Or in `jros2.properties`:
```properties
fastdds.interface.whitelist=192.168.1.100, eth0
```

**Supported formats:**
- IP addresses: `192.168.1.100`
- Interface names: `eth0`, `wlan0`, `lo`
- CIDR notation: `192.168.1.0/24` (automatically expanded to matching local interfaces)

The loopback interface (127.0.0.1) is automatically added to enable local discovery.

See [Network Interface Whitelisting](#network-interface-whitelisting) for more details.

### Node Printout

Disable node configuration printout on creation (useful for cleaner logs):

```java
System.setProperty("jros2.node.printout", "false");
```

## Programmatic Configuration

For more control, use `jros2Settings` classes:

```java
import us.ihmc.jros2.*;

// Priority-based settings
jros2Settings[] settings = new jros2Settings[] {
    new jros2SettingsProp(),     // System properties (highest priority)
    new jros2SettingsFile(),     // jros2.properties file
    new jros2SettingsEnv(),      // Environment variables
    new jros2SettingsDefault()   // Defaults (lowest priority)
};

jros2 instance = new jros2(settings);

// Now use jros2.get() to access the singleton
ROS2Node node = new ROS2Node("my_node");
```

## All Available Settings

| Setting | Property Name | Environment Variable | Default |
|---------|---------------|---------------------|---------|
| Domain ID | `fastdds.domain.id` | `ROS_DOMAIN_ID` | 0 |
| Intraprocess Delivery | `fastdds.intraprocess.delivery` | - | false |
| Shared Memory | `fastdds.shm.enabled` | - | true |
| Profile Name | `fastdds.profile.name` | - | - |
| Interface Whitelist | `fastdds.interface.whitelist` | - | - |
| Node Printout | `jros2.node.printout` | - | true |

## Android Configuration

On Android, settings work the same way, but environment variables are not available. Use system properties or properties file:

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Configure before creating nodes
        System.setProperty("fastdds.domain.id", "42");
        System.setProperty("fastdds.intraprocess.delivery", "true");
        
        ROS2Node node = new ROS2Node("android_node");
        // ...
    }
}
```

## Checking Current Settings

```java
jros2 config = jros2.get();

System.out.println("Domain ID: " + config.rosDomainId());
System.out.println("Intraprocess: " + config.intraprocessDelivery());

// Get settings sources
jros2Settings[] sources = config.getSettingsSources();
for (jros2Settings source : sources) {
    if (source.hasROSDomainId()) {
        System.out.println("Domain ID from: " + source.getSourceName());
    }
}
```

## Example: jros2.properties File

Create `jros2.properties` in your project root or classpath:

```properties
# ROS 2 Domain ID
fastdds.domain.id=100

# Enable intraprocess delivery for better performance
fastdds.intraprocess.delivery=true

# Disable shared memory if having issues
# fastdds.shm.enabled=false
```

## Troubleshooting

### Domain ID Not Being Applied

Check the priority order. Constructor parameters override all other settings:

```java
// This will use domain ID 42, not the properties file setting
ROS2Node node = new ROS2Node("my_node", 42);
```

### Properties File Not Found

Ensure `jros2.properties` is in:
- Current working directory, or
- Classpath (e.g., `src/main/resources/`)

### Environment Variables on Windows

On Windows, set environment variables via System Properties or command line:

```cmd
set ROS_DOMAIN_ID=42
java -jar myapp.jar
```

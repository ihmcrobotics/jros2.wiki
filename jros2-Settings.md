jros2 provides multiple ways to configure ROS 2 settings such as domain ID, without requiring environment variables or ROS 2 installation.

## Configuration Priority

Settings are loaded in this order (first match wins):

1. **System properties** (e.g. `-Dros.domain.id=42`)
2. **Environment variables** (e.g. `ROS_DOMAIN_ID`)
3. **`jros2.properties` file**
4. **Defaults**

Passing `domainId` to `new ROS2Node(name, domainId)` always uses that value for that node (independent of the above).

## Domain ID Configuration

### Method 1: Constructor Parameter (Highest Priority)

```java
ROS2Node node = new ROS2Node("my_node", 42); // Domain ID 42
```

### Method 2: System Property

```bash
java -Dros.domain.id=42 -jar myapp.jar
```

Or in code before creating nodes:

```java
System.setProperty("ros.domain.id", "42");
ROS2Node node = new ROS2Node("my_node");
```

### Method 3: Properties File

Create `jros2.properties` in the working directory, classpath (`src/main/resources/`), or `~/.ihmc/jros2.properties`:

```properties
jros2.ros.domain.id=42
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
jros2.fastdds.intraprocess.delivery=true
```

See [Intraprocess Delivery](Intraprocess-Delivery.md) for caveats (blocking publish when enabled).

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
jros2.fastdds.interface.whitelist=192.168.1.100, eth0
```

**Supported formats:**
- IP addresses: `192.168.1.100`
- Interface names: `eth0`, `wlan0`, `lo`
- CIDR notation: `192.168.1.0/24` (automatically expanded to matching local interfaces)

The loopback interface (127.0.0.1) is automatically added to enable local discovery.

### Node Printout

Disable node configuration printout on creation (useful for cleaner logs):

```java
System.setProperty("jros2.node.printout", "false");
```

## Programmatic Configuration

The default source order is built in — you normally only need `jros2.load()` (called automatically) and `jros2.get()`:

```java
jros2 config = jros2.get();
System.out.println("Domain ID: " + config.rosDomainId());
System.out.println("Intraprocess: " + config.intraprocessDelivery());
```

## All Available Settings

| Setting | System Property | Environment Variable | jros2.properties key | Default |
|---------|-----------------|---------------------|----------------------|---------|
| Domain ID | `ros.domain.id` | `ROS_DOMAIN_ID` | `jros2.ros.domain.id` | 0 |
| Intraprocess Delivery | `fastdds.intraprocess.delivery` | `FASTDDS_INRAPROCESS_DELIVERY` | `jros2.fastdds.intraprocess.delivery` | false |
| Interface Whitelist | `fastdds.interface.whitelist` | `FASTDDS_INTERFACE_WHITELIST` | `jros2.fastdds.interface.whitelist` | (none) |
| Node Printout | `jros2.node.printout` | — | — | true |

## Android Configuration

On Android, settings work the same way, but environment variables are not available. Use system properties or properties file:

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // Configure before creating nodes
        System.setProperty("ros.domain.id", "42");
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
jros2.ros.domain.id=100

# Enable intraprocess delivery for better performance
jros2.fastdds.intraprocess.delivery=true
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

# Custom Messages, Services, and Actions

jros2 includes bundled Java bindings for standard ROS 2 packages (`std_msgs`, `std_srvs`, `geometry_msgs`, `sensor_msgs`, `nav_msgs`, `action_msgs`, `rcl_interfaces`, `unique_identifier_msgs`, `example_interfaces`, `tf2_msgs`, `trajectory_msgs`, `visualization_msgs`, `diagnostic_msgs`, etc.).

For your own [ROS 2 interfaces](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Interfaces.html), you can either:
1. **Generate Java classes** from `.msg`, `.srv`, and `.action` files with the jros2 Gradle plugin (recommended).
2. **Hand-write `ROS2Message` implementations** for custom Java classes.

## Approach 1: Auto-Generated Interfaces (Recommended)

### Setup

Apply the jros2 Gradle plugin in your project:

**settings.gradle.kts**
```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven {
            url = uri("https://robotlabfiles.ihmc.us/repository/")
        }
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven {
            url = uri("https://robotlabfiles.ihmc.us/repository/")
        }
    }
}
```

**build.gradle.kts**
```kotlin
plugins {
    id("java")
    id("us.ihmc.jros2.generator") version "1.6.0" // Use latest version
}
```

Latest plugin versions: https://robotlabfiles.ihmc.us/repository/us/ihmc/jros2/generator/us.ihmc.jros2.generator.gradle.plugin

### Create Your Interface Definitions

Put `.msg`, `.srv`, and `.action` files in the standard ROS 2 package layout (`msg/`, `srv/`, `action/`) alongside a `package.xml`:

`my_interfaces/msg/MyPoint3D.msg`:
```
float64 x
float64 y
float64 z
```

`my_interfaces/srv/ScalePoint.srv`:
```
MyPoint3D point
float64 scale
---
MyPoint3D scaled
```

`my_interfaces/action/MoveToPoint.action`:
```
MyPoint3D target
---
bool reached
---
float64 distance_remaining
```

`my_interfaces/package.xml`:
```xml
<?xml version="1.0"?>
<package format="3">
  <name>my_interfaces</name>
  <version>0.0.1</version>
  <description>My custom interfaces</description>
  <maintainer email="you@example.com">Your Name</maintainer>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>
  <build_depend>rosidl_default_generators</build_depend>
  <exec_depend>rosidl_default_runtime</exec_depend>
  <member_of_group>rosidl_interface_packages</member_of_group>
</package>
```

### Configure the Gradle Task

**build.gradle.kts**
```kotlin
import us.ihmc.jros2.generator.jros2GenTask

tasks.register<jros2GenTask>("generateMyInterfaces") {
    packagePaths = listOf(
        // Path to your interface package (must contain package.xml)
        projectDir.resolve("my_interfaces").absolutePath
    )

    // Optional: external ROS 2 package directories referenced by your interfaces,
    // used to compute RIHS01 type hashes (bundled ROS 2 interfaces resolve automatically)
    // dependencyPaths = listOf("/opt/ros/jazzy/share")

    // Generated files will go in src/main/java
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
}

tasks.named("compileJava") {
    dependsOn("generateMyInterfaces")
}
```

### Generate Classes

```bash
./gradlew generateMyInterfaces
```

What gets generated:
- **`.msg`** (`MyPoint3D.msg`) -> `my_interfaces.MyPoint3D`
- **`.srv`** (`ScalePoint.srv`) -> `ScalePoint_Request`, `ScalePoint_Response` (carrying both `typeHash` and `serviceTypeHash`), and descriptor `ScalePoint` with `ScalePoint.TYPE` (falls back to `ScalePoint_Service` if a `.msg` in the same package has the same name)
- **`.action`** (`MoveToPoint.action`) -> `MoveToPoint_Goal`, `MoveToPoint_Result`, `MoveToPoint_Feedback`, the five derived wire messages (`_SendGoal_Request`, `_SendGoal_Response`, `_GetResult_Request`, `_GetResult_Response`, `_FeedbackMessage`), and descriptor `MoveToPoint` with `MoveToPoint.TYPE` (falls back to `MoveToPoint_Action` on name collision)

Generated message classes include:
- RIHS01 type hashes (`typeHash`, plus `serviceTypeHash` on service requests/responses for `sertypehash` on ROS 2 Kilted+)
- Copy constructors and deep-copy `set(...)` (including nested `IDLObjectSequence` elements)
- Allocation-free `StringBuilder` getters and `CharSequence` setters for string fields
- `ROS2Message.WithHeader` when the message has a `std_msgs/Header header` field (for reflection-free age statistics)
- Automatic cleanup of orphaned generated files (set `cleanOutputDir = true` to wipe `outputDir` before generation when it only holds generated code)

The parser follows `rosidl_adapter` rules and fails generation on invalid syntax, out-of-range defaults, wrong separator counts, or unsupported constructs (constant arrays, bounded string constants, or deprecated `time`/`duration` fields).

### Use Generated Interfaces

```java
import my_interfaces.MyPoint3D;
import my_interfaces.ScalePoint;
import us.ihmc.jros2.*;

try (ROS2Node node = new ROS2Node("example_node"))
{
    ROS2Topic<MyPoint3D> topic = new ROS2Topic<>("/my_point", MyPoint3D.class);
    ROS2Publisher<MyPoint3D> publisher = node.createPublisher(topic);

    MyPoint3D point = new MyPoint3D();
    point.setX(1.0);
    point.setY(2.0);
    point.setZ(3.0);
    publisher.publish(point);

    node.createService("/scale_point", ScalePoint.TYPE, (req, res) ->
    {
        res.getScaled().setX(req.getPoint().getX() * req.getScale());
        res.getScaled().setY(req.getPoint().getY() * req.getScale());
        res.getScaled().setZ(req.getPoint().getZ() * req.getScale());
    });
}
```

## Approach 2: Hand-Written Message Adapters

You can implement `ROS2Message<T>` directly for custom Java classes:

```java
package us.ihmc;

import us.ihmc.fastddsjava.cdr.CDRBuffer;
import us.ihmc.jros2.ROS2Message;

public class MyPoint3DMessage implements ROS2Message<MyPoint3DMessage>
{
    // REQUIRED: Static name field matching the ROS 2 DDS type name
    public static final String name = "my_interfaces::msg::dds_::MyPoint3D_";

    // OPTIONAL: RIHS01 type hash (shown by ros2 topic info -v on Iron+)
    // public static final String typeHash = "RIHS01_...";

    private double x;
    private double y;
    private double z;

    // REQUIRED: Public no-argument constructor
    public MyPoint3DMessage() {}

    @Override
    public int calculateSizeBytes(int currentAlignment)
    {
        int initialAlignment = currentAlignment;
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // x
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // y
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // z
        return currentAlignment - initialAlignment;
    }

    @Override
    public void serialize(CDRBuffer buffer)
    {
        buffer.writeDouble(x);
        buffer.writeDouble(y);
        buffer.writeDouble(z);
    }

    @Override
    public void deserialize(CDRBuffer buffer)
    {
        x = buffer.readDouble();
        y = buffer.readDouble();
        z = buffer.readDouble();
    }

    @Override
    public void set(MyPoint3DMessage from)
    {
        this.x = from.x;
        this.y = from.y;
        this.z = from.z;
    }
}
```

Messages without fields (like `std_msgs/Empty`) must call `buffer.writeStructureDummyMember()` / `buffer.readStructureDummyMember()` so `rclcpp` and `rclpy` accept them.

## CDR Serialization Reference

Common `CDRBuffer` methods for hand-written messages:

- **Primitives**: `writeByte`/`readByte`, `writeShort`/`readShort`, `writeInt`/`readInt`, `writeLong`/`readLong`, `writeFloat`/`readFloat`, `writeDouble`/`readDouble`, `writeBoolean`/`readBoolean`, `writeChar`/`readChar`
- **Strings**: `writeString(StringBuilder)` / `readString(StringBuilder)` (UTF-8), `writeWString(StringBuilder)` / `readWString(StringBuilder)` (UTF-16 code units as uint32, matching `rmw_fastrtps`)
- **Bulk primitive arrays**: `writeByteArray`/`readByteArray`, `writeShortArray`/`readShortArray`, `writeIntArray`/`readIntArray`, `writeLongArray`/`readLongArray`, `writeFloatArray`/`readFloatArray`, `writeDoubleArray`/`readDoubleArray`
- **Sequences**: `writeSequenceLength(int)` / `readSequenceLength(minElementSizeBytes, maxSize)` (checks remaining bytes before allocation and throws `CDRDeserializationException` on malformed input)
- **Empty structures**: `writeStructureDummyMember()` / `readStructureDummyMember()`

## Type Mapping

Use `typeToClass` on `jros2GenTask` to map a ROS 2 type to a custom Java class:

```kotlin
tasks.register<jros2GenTask>("generateMyInterfaces") {
    packagePaths = listOf(projectDir.resolve("my_interfaces").absolutePath)
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
    typeToClass = mapOf(
        "geometry_msgs/Point32" to "com.example.MyCustomPoint32"
    )
}
```

## Complete Example

See [examples/custom-message-class](https://github.com/ihmcrobotics/jros2/tree/develop/examples/custom-message-class) in the repository.

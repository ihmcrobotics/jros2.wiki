Using [custom interfaces](https://docs.ros.org/en/humble/Concepts/Basic/About-Interfaces.html) allows you to define your own ROS 2 message types for use with jros2.

jros2 supports generating Java classes from **`.msg`** files using the jros2 Gradle plugin. Services (`.srv`) and actions (`.action`) are not generated yet.

## Two Approaches

1. **Auto-generate Java classes** from `.msg` files using the jros2 Gradle plugin (recommended)
2. **Hand-write custom `ROS2Message` implementations** for your own Java classes

## Approach 1: Auto-Generated Messages (Recommended)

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
    id("us.ihmc.jros2.generator") version "1.5.1" // Use latest version
}
```

Latest plugin versions: https://robotlabfiles.ihmc.us/repository/us/ihmc/jros2/generator/us.ihmc.jros2.generator.gradle.plugin

### Create Your Message Definition

Create a `.msg` file, for example `my_interfaces/msg/MyPoint3D.msg`:

```
float64 x
float64 y
float64 z
```

Include a `package.xml` in the package directory:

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

tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(
        // Path to your interface package (must contain package.xml)
        projectDir.resolve("my_interfaces").absolutePath
    )

    // Optional: external ROS 2 package directories referenced by your messages,
    // used to compute RIHS01 type hashes (bundled ROS 2 interfaces are resolved automatically)
    // dependencyPaths = listOf("/opt/ros/jazzy/share")

    // Generated files will go in src/main/java
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
}

tasks.named("compileJava") {
    dependsOn("generateMyMessages")
}
```

### Generate Classes

```bash
./gradlew generateMyMessages
```

This generates `my_interfaces.MyPoint3D` with:
- RIHS01 type hash (`typeHash`, advertised to ROS 2 Iron+ tools like `ros2 topic info -v`)
- Copy constructors and deep-copy `set(...)` (including nested `IDLObjectSequence` elements)
- Allocation-free `StringBuilder` getters and `CharSequence` setters for string fields
- `ROS2Message.WithHeader` implementation when the message has a `std_msgs/Header header` field (for reflection-free age statistics)
- Automatic removal of orphaned generated files (set `cleanOutputDir = true` to wipe `outputDir` before generation when it holds generated files exclusively)

The `.msg` parser follows `rosidl_adapter` rules and fails generation on invalid syntax, out-of-range defaults, or unsupported constructs (such as constant arrays, bounded string constants, or deprecated `time`/`duration` fields).

### Use Generated Messages

```java
import my_interfaces.MyPoint3D;
import us.ihmc.jros2.*;

public class Example {
    public static void main(String[] args) {
        try (ROS2Node node = new ROS2Node("example_node")) {
            ROS2Topic<MyPoint3D> topic = new ROS2Topic<>("/my_point", MyPoint3D.class);
            ROS2Publisher<MyPoint3D> publisher = node.createPublisher(topic);

            MyPoint3D point = new MyPoint3D();
            point.setX(1.0);
            point.setY(2.0);
            point.setZ(3.0);
            publisher.publish(point);
        }
    }
}
```

## Approach 2: Hand-Written Message Adapters

You can also implement `ROS2Message<T>` directly for custom Java classes:

```java
package us.ihmc;

import us.ihmc.fastddsjava.cdr.CDRBuffer;
import us.ihmc.jros2.ROS2Message;

public class MyPoint3DMessage implements ROS2Message<MyPoint3DMessage> {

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
    public int calculateSizeBytes(int currentAlignment) {
        int initialAlignment = currentAlignment;
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // x
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // y
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // z
        return currentAlignment - initialAlignment;
    }

    @Override
    public void serialize(CDRBuffer buffer) {
        buffer.writeDouble(x);
        buffer.writeDouble(y);
        buffer.writeDouble(z);
    }

    @Override
    public void deserialize(CDRBuffer buffer) {
        x = buffer.readDouble();
        y = buffer.readDouble();
        z = buffer.readDouble();
    }

    @Override
    public void set(MyPoint3DMessage from) {
        this.x = from.x;
        this.y = from.y;
        this.z = from.z;
    }
}
```

Messages without fields (like `std_msgs/Empty`) should call `buffer.writeStructureDummyMember()` / `buffer.readStructureDummyMember()` so `rclcpp` and `rclpy` accept them.

## CDR Serialization Reference

Common `CDRBuffer` methods for hand-written messages:

- **Primitives**: `writeByte`/`readByte`, `writeShort`/`readShort`, `writeInt`/`readInt`, `writeLong`/`readLong`, `writeFloat`/`readFloat`, `writeDouble`/`readDouble`, `writeBoolean`/`readBoolean`, `writeChar`/`readChar`
- **Strings**: `writeString(StringBuilder)` / `readString(StringBuilder)` (UTF-8), `writeWString(StringBuilder)` / `readWString(StringBuilder)` (UTF-16 code units as uint32, matching `rmw_fastrtps`)
- **Bulk primitive arrays**: `writeByteArray`/`readByteArray`, `writeShortArray`/`readShortArray`, `writeIntArray`/`readIntArray`, `writeLongArray`/`readLongArray`, `writeFloatArray`/`readFloatArray`, `writeDoubleArray`/`readDoubleArray`
- **Sequences**: `writeSequenceLength(int)` / `readSequenceLength(minElementSizeBytes, maxSize)` (validates remaining bytes before allocation and throws `CDRDeserializationException` on malformed input)
- **Empty structures**: `writeStructureDummyMember()` / `readStructureDummyMember()`

## Type Mapping

Use `typeToClass` on `jros2GenTask` to map a ROS 2 type to a custom Java class:

```kotlin
tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(projectDir.resolve("my_interfaces").absolutePath)
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
    typeToClass = mapOf(
        "geometry_msgs/Point32" to "com.example.MyCustomPoint32"
    )
}
```

## Complete Example

See [examples/custom-message-class](https://github.com/ihmcrobotics/jros2/tree/develop/examples/custom-message-class) in the repository.

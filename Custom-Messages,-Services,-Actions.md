Using [custom interfaces](https://docs.ros.org/en/humble/Concepts/Basic/About-Interfaces.html) is an essential part of ROS 2 that allows developers to define what data to share between nodes. Using custom interfaces is possible with jros2 and easy to do.

jros2 supports generating Java classes from **`.msg`** files using the jros2 Gradle plugin. Services (`.srv`) and actions (`.action`) are not generated yet.

## Two Approaches

There are two ways to use custom messages in jros2:

1. **Auto-generate Java classes** from .msg files using the jros2 Gradle plugin
2. **Hand-write custom ROS2Message implementations** for your own Java classes

## Approach 1: Auto-Generated Messages (Recommended)

### Setup

Generating Java classes requires the jros2 Gradle Plugin to be applied to your project:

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
    id("us.ihmc.jros2.generator") version "1.5.0" // Use latest version
}
```

Find the latest version here: https://robotlabfiles.ihmc.us/repository/us/ihmc/jros2/generator/us.ihmc.jros2.generator.gradle.plugin

### Create Your Message Definition

Create your ROS 2 message file. For example, `my_interfaces/msg/MyPoint3D.msg`:

```
float64 x
float64 y
float64 z
```

Make sure you have a `package.xml` in your interface package directory:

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

### Configure Gradle Task

Create a Gradle task to generate Java classes:

**build.gradle.kts**
```kotlin
import us.ihmc.jros2.generator.jros2GenTask

tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(
        // Path to your interface package (must contain package.xml)
        projectDir.resolve("my_interfaces").absolutePath
    )

    // Generated files will go in src/main/java
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
}

// Make compileJava depend on generation
tasks.named("compileJava") {
    dependsOn("generateMyMessages")
}
```

### Generate Classes

Run the Gradle task:

```bash
./gradlew generateMyMessages
```

This generates Java classes in the format: `my_interfaces.MyPoint3D`

**Note:** In versions before 1.2.0, classes were generated as `my_interfaces.msg.dds.MyPoint3D`

**jros2 1.4.0+:** Generated messages include copy constructors. After regeneration, orphaned generated files are removed automatically. To wipe the output directory before generation (only when `outputDir` contains generated files exclusively), set `cleanOutputDir = true` on the `jros2GenTask`.

### Use Generated Messages

```java
import my_interfaces.MyPoint3D;
import us.ihmc.jros2.*;

public class Example {
    public static void main(String[] args) {
        ROS2Node node = new ROS2Node("example_node");
        ROS2Topic<MyPoint3D> topic = new ROS2Topic<>("/my_point", MyPoint3D.class);
        
        // Create publisher
        ROS2Publisher<MyPoint3D> publisher = node.createPublisher(topic);
        
        // Publish message
        MyPoint3D point = new MyPoint3D();
        point.setX(1.0);
        point.setY(2.0);
        point.setZ(3.0);
        publisher.publish(point);
        
        node.close();
    }
}
```

## Approach 2: Hand-Written Message Adapters

For advanced users who want to use their own Java classes with ROS 2, you can hand-write a `ROS2Message` implementation.

### Step 1: Create Your Domain Class

```java
package us.ihmc;

public class MyPoint3D {
    private double x;
    private double y;
    private double z;

    public MyPoint3D() {
        x = Double.NEGATIVE_INFINITY;
        y = Double.NEGATIVE_INFINITY;
        z = Double.NEGATIVE_INFINITY;
    }

    public double getX() { return x; }
    public void setX(double x) { this.x = x; }
    
    public double getY() { return y; }
    public void setY(double y) { this.y = y; }
    
    public double getZ() { return z; }
    public void setZ(double z) { this.z = z; }
    
    public MyPoint3D set(MyPoint3D other) {
        this.x = other.x;
        this.y = other.y;
        this.z = other.z;
        return this;
    }
}
```

### Step 2: Create ROS2Message Adapter

```java
package us.ihmc;

import us.ihmc.fastddsjava.cdr.CDRBuffer;
import us.ihmc.jros2.ROS2Message;

public class MyPoint3DMessage implements ROS2Message<MyPoint3DMessage> {
    
    // REQUIRED: Static name field matching the ROS 2 type name
    public static final String name = "my_interfaces::msg::dds_::MyPoint3D_";
    
    private final MyPoint3D src;

    // REQUIRED: No-argument constructor
    public MyPoint3DMessage() {
        src = new MyPoint3D();
    }

    public MyPoint3DMessage(MyPoint3D src) {
        this.src = src;
    }

    @Override
    public int calculateSizeBytes(int currentAlignment) {
        int initialAlignment = currentAlignment;
        
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // x (float64)
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // y (float64)
        currentAlignment += 8 + CDRBuffer.alignment(currentAlignment, 8); // z (float64)
        
        return currentAlignment - initialAlignment;
    }

    @Override
    public void serialize(CDRBuffer buffer) {
        buffer.writeDouble(src.getX());
        buffer.writeDouble(src.getY());
        buffer.writeDouble(src.getZ());
    }

    @Override
    public void deserialize(CDRBuffer buffer) {
        src.setX(buffer.readDouble());
        src.setY(buffer.readDouble());
        src.setZ(buffer.readDouble());
    }

    @Override
    public void set(MyPoint3DMessage from) {
        src.set(from.src);
    }

    public MyPoint3D getSrc() {
        return src;
    }
}
```

### Step 3: Use Your Adapter

```java
import us.ihmc.jros2.*;

public class CustomMessageExample {
    public static void main(String[] args) {
        ROS2Node node = new ROS2Node("custom_node");
        ROS2Topic<MyPoint3DMessage> topic = 
            new ROS2Topic<>("/my_point", MyPoint3DMessage.class);
        
        // Publisher
        ROS2Publisher<MyPoint3DMessage> publisher = node.createPublisher(topic);
        
        MyPoint3D point = new MyPoint3D();
        point.setX(1.0);
        point.setY(2.0);
        point.setZ(3.0);
        
        publisher.publish(new MyPoint3DMessage(point));
        
        // Subscriber
        node.createSubscription(topic, reader -> {
            MyPoint3DMessage msg = reader.read();
            MyPoint3D receivedPoint = msg.getSrc();
            System.out.println("Received: " + 
                receivedPoint.getX() + ", " + 
                receivedPoint.getY() + ", " + 
                receivedPoint.getZ());
        });
        
        node.close();
    }
}
```

## Complex Messages with Arrays

Example message with arrays:

**MyPoint3DList.msg**
```
sensor_msgs/Image s
my_interfaces/MyPoint3D[] point_list
```

After generation, use it like:

```java
import my_interfaces.MyPoint3DList;
import my_interfaces.MyPoint3D;

MyPoint3DList pointList = new MyPoint3DList();

// Add points to the list
for (int i = 0; i < 10; i++) {
    MyPoint3D point = new MyPoint3D();
    point.setX(i * 1.0);
    point.setY(i * 2.0);
    point.setZ(i * 3.0);
    pointList.getPointList().add(point);
}

publisher.publish(pointList);
```

## CDR Serialization Reference

When hand-writing messages, use these CDRBuffer methods:

### Writing (Serialization)
- `buffer.writeByte(byte)` - int8, uint8
- `buffer.writeShort(short)` - int16, uint16
- `buffer.writeInt(int)` - int32, uint32
- `buffer.writeLong(long)` - int64, uint64
- `buffer.writeFloat(float)` - float32
- `buffer.writeDouble(double)` - float64
- `buffer.writeBoolean(boolean)` - bool
- `buffer.writeString(StringBuilder)` - string

### Reading (Deserialization)
- `buffer.readByte()` - int8, uint8
- `buffer.readShort()` - int16, uint16
- `buffer.readInt()` - int32, uint32
- `buffer.readLong()` - int64, uint64
- `buffer.readFloat()` - float32
- `buffer.readDouble()` - float64
- `buffer.readBoolean()` - bool
- `buffer.readString(StringBuilder)` - string

### Arrays
For arrays, write/read the size first, then the elements:

```java
// Serialize array
buffer.writeInt(array.length);
for (double value : array) {
    buffer.writeDouble(value);
}

// Deserialize array
int size = buffer.readInt();
double[] array = new double[size];
for (int i = 0; i < size; i++) {
    array[i] = buffer.readDouble();
}
```

## Type Mapping

Use the `typeToClass` parameter to map ROS 2 types to your custom Java classes:

```kotlin
tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(
        projectDir.resolve("my_interfaces").absolutePath
    )
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }!!.absolutePath
    
    // Map Point32 type to custom implementation
    typeToClass = mapOf(
        "geometry_msgs/Point32" to "com.example.MyCustomPoint32"
    )
}
```

## Services and Actions

Services (`.srv`) and actions (`.action`) are **not** generated by the jros2 plugin yet — use `.msg` files only.

## Complete Example

See the [custom-message-class example](https://github.com/ihmcrobotics/jros2/tree/develop/examples/custom-message-class) in the jros2 repository for a complete working example.

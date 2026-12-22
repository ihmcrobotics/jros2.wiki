<div align="left">
  <img src="https://raw.githubusercontent.com/ihmcrobotics/jros2/develop/media/jros2.png" width="20%" /><br>
</div>
<br>
Welcome to the jros2 Wiki!
<hr>

Documentation:
- [Creating a Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes)
- [Creating a Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics)
- [Creating a Publisher](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers)
- [Creating a Subscription](https://github.com/ihmcrobotics/jros2/wiki/Creating-Subscriptions)
- [Services](https://github.com/ihmcrobotics/jros2/wiki/Services)
- [Parameters](https://github.com/ihmcrobotics/jros2/wiki/Parameters)
- [Actions](https://github.com/ihmcrobotics/jros2/wiki/Actions)
- [Custom Messages, Services, Actions](https://github.com/ihmcrobotics/jros2/wiki/Custom-Messages,-Services,-Actions)
- [Complete Talker Listener Example](https://github.com/ihmcrobotics/jros2/blob/develop/examples/ros2-talker-listener/src/main/java/us/ihmc/TalkerListener.java)
- [Non-blocking and Allocation-Free API](https://github.com/ihmcrobotics/jros2/wiki/Non%E2%80%90blocking-and-Allocation-Free-API)
- [jros2 Settings](https://github.com/ihmcrobotics/jros2/wiki/jros2-Settings)
- [Network Interface Whitelisting](https://github.com/ihmcrobotics/jros2/wiki/Network-Interface-Whitelisting)
- [Intraprocess Delivery](https://github.com/ihmcrobotics/jros2/wiki/Intraprocess-Delivery)
- [Large Messages and Shared Memory](https://github.com/ihmcrobotics/jros2/wiki/Large-Messages-and-Shared-Memory)
- [SROS2 Security](https://github.com/ihmcrobotics/jros2/wiki/SROS2-Security)
- [Android Support](https://github.com/ihmcrobotics/jros2/wiki/Android-Support)

jros2 is a Java library for ROS 2 that does not require a local ROS 2 installation. Create ROS 2 nodes, publishers, subscriptions, services, parameters, and actions directly from Java 17+.

**Maven (Desktop - Linux, Windows, macOS):**

Add the repository in `pom.xml`:
```xml
<repositories>
  <repository>
    <id>ihmc-repo</id>
    <url>https://robotlabfiles.ihmc.us/repository/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>us.ihmc</groupId>
    <artifactId>jros2</artifactId>
    <version>1.6.0</version>  <!-- or latest from IHMC Maven -->
  </dependency>
</dependencies>
```

**Gradle (Desktop - Linux, Windows, macOS):**

Add the repository in `settings.gradle.kts`:
```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven {
            url = uri("https://robotlabfiles.ihmc.us/repository/")
        }
    }
}
```

Then add the dependency in `build.gradle.kts`:
```kotlin
dependencies {
  implementation("us.ihmc:jros2:1.6.0")  // or latest from IHMC Maven
}
```

**Gradle (Android):**

Add the repository in `settings.gradle.kts`:
```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://robotlabfiles.ihmc.us/repository/")
        }
    }
}
```

Then add the dependency in `build.gradle.kts`:
```kotlin
dependencies {
  implementation("us.ihmc:jros2-android:1.6.0")  // or latest from IHMC Maven
}
```

## Supported Platforms

jros2 works on:
- **Linux (glibc 2.31+)** (Ubuntu 20.04+ or similar: `x86_64`, `arm64`, `armhf`, `riscv64`)
  - Works on Raspberry Pi 2+ (including Zero 2) and NVIDIA Jetson
- **Linux (musl / Alpine)** (`x86_64`, `arm64`; needs `apk add libstdc++`)
- **Windows** (Windows 10+, `x86_64` and `ARM64`)
- **macOS** (macOS 12+, Intel and Apple Silicon)
- **Android** (Android 8.0+ / API 26+, `arm64-v8a`, `armeabi-v7a`, and `x86_64`, with 16 KB page-size support)

ROS 2 compatible distros: `foxy`, `galactic`, `humble`, `jazzy`, `kilted`, `lyrical`. (When interoperating with `foxy` or `galactic`, set `ROS_DISTRO` so jros2 uses the Humble graph format.)

## Features

- Java ROS 2 library with no ROS 2 installation required
- Bundled native libraries for all supported platforms (Fast-DDS `3.6.2` via hand-written JNI)
- Publishers, subscriptions, services, parameters, and actions, wire-compatible with `rclcpp`, `rclpy`, and `ros2` CLI tools
- Gradle generator plugin (`us.ihmc.jros2.generator`) for `.msg`, `.srv`, and `.action` files with RIHS01 type hashes
- ROS 2 graph visibility (`ros2 node list`, `ros2 node info`, `ros2 topic/service/param/action`) with namespaces, ROS 2 naming rules, and RIHS01 `typehash` / `sertypehash` user data
- UTF-8 strings and wide strings, byte-compatible with `rclcpp` and `rclpy`
- SROS2 / DDS-Security support on Linux, Linux musl, and Android
- ROS 2 discovery settings (`ROS_DOMAIN_ID`, `ROS_LOCALHOST_ONLY`, `ROS_AUTOMATIC_DISCOVERY_RANGE`, `ROS_STATIC_PEERS`)
- Shared DDS participants (`ROS2Context`), callback executors (`ROS2CallbackExecutor`), and native Fast-DDS thread settings (`ROS2ThreadSettings`)
- Large messages over shared memory (4 MiB default segment) without Fast-DDS repair delays
- Thread-safe, allocation-free steady-state hot paths (publishing, receiving, CDR serialization, and statistics)
- Intraprocess delivery (`USER_DATA_ONLY`) for zero-copy in-process communication
- Full ROS 2 QoS presets (`DEFAULT`, `RELIABLE`, `BEST_EFFORT`, `SENSOR_DATA`, `PARAMETERS`, `SERVICES_DEFAULT`, `PARAMETER_EVENTS`, `ACTION_STATUS_DEFAULT`, `ROSOUT`, `CLOCK`, `SYSTEM_DEFAULT`) and topic-level QoS on `ROS2Topic`
- Bundled `std_msgs` types use `String_` and `Byte_` for Java-reserved names
- Transport customization (UDP, TCP, Shared Memory) and interface whitelisting
- Opt-in statistics tracking for publishers and subscriptions
- Sample metadata via `SampleInfo` (timestamps, states, and RTPS sample identities) and subscription matching callbacks with remote publisher `Guid`

<div align="left">
  <img src="https://raw.githubusercontent.com/ihmcrobotics/jros2/develop/media/jros2.png" width="20%" /><br>
</div>
<br>
Welcome to the jros2 Wiki!
<hr>

Getting started with jros2:
- [Creating a Node](https://github.com/ihmcrobotics/jros2/wiki/Creating-Nodes)
- [Creating a Topic](https://github.com/ihmcrobotics/jros2/wiki/Creating-Topics)
- [Creating a Publisher](https://github.com/ihmcrobotics/jros2/wiki/Creating-Publishers)
- [Creating a Subscription](https://github.com/ihmcrobotics/jros2/wiki/Creating-Subscriptions)
- [Custom Messages, Services, Actions](https://github.com/ihmcrobotics/jros2/wiki/Custom-Messages,-Services,-Actions)
- [Complete Talker Listener Example](https://github.com/ihmcrobotics/jros2/blob/develop/examples/ros2-talker-listener/src/main/java/us/ihmc/TalkerListener.java)
- [Android Support](https://github.com/ihmcrobotics/jros2/wiki/Android-Support)

jros2 is the easiest way to use ROS 2 from Java. Create ROS 2 publishers, subscriptions in Java without installing ROS 2! Just add jros2 as a Maven or Gradle dependency to your project (replace jros2-version with the latest version):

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
    <version>1.5.1</version>  <!-- or latest from IHMC Maven -->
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
  implementation("us.ihmc:jros2:1.5.1")  // or latest from IHMC Maven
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
  implementation("us.ihmc:jros2-android:1.5.1")  // or latest from IHMC Maven
}
```

## Supported Platforms

jros2 works on:
- **Linux** (Ubuntu 20.04+, x86_64, arm64, armhf)
  - Tested on x86_64 and ARM64 systems
  - Works on Raspberry Pi (all versions) and NVIDIA Jetson
- **Windows** (Windows 10+, x86_64 and ARM64) (ARM64: jros2 1.5.1+)
- **macOS** (macOS 13+, Intel and Apple Silicon)
- **Android** (Android 8.0+ / API 26+, arm64-v8a, armeabi-v7a, and x86_64) (`armeabi-v7a`: jros2 1.5.1+)

ROS 2 compatible and tested distros: `foxy`, `humble`, `jazzy`, `kilted`, `lyrical` (jros2 1.5.0+).
On Foxy, ros2→jros2 interop is tested; jros2→`ros2 topic echo` is covered on Humble+.

## Features

- Pure Java ROS 2 implementation
- No ROS 2 installation required
- Native library support for all platforms (Fast-DDS `3.6.2` via hand-written JNI) (jros2 1.5.0+)
- Thread-safe API
- Allocation-free publishing with AsyncROS2Node (including idle publish-thread wait: jros2 1.5.1+)
- Intraprocess delivery for zero-copy communication
- Quality of Service (QoS) profile support
- Topic-level QoS on `ROS2Topic` — define QoS once and have it propagate to publishers/subscriptions (jros2 1.4.0+)
- Bundled `std_msgs` types use `String_` and `Byte_` for Java-reserved names (jros2 1.4.0+)
- Transport customization (UDP, TCP, Shared Memory)
- Statistics tracking for publishers and subscriptions
- Sample metadata via `SampleInfo` (source/reception timestamps, sample state) (jros2 1.3.0+)
- Subscription matching callbacks with remote publisher `Guid` (jros2 1.3.0+)
- Correct CDR size calculation for sequences of variable-size structs (e.g. `TFMessage`) (jros2 1.5.0+)

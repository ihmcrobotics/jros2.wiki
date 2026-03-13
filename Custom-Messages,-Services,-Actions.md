Using [custom interfaces](https://docs.ros.org/en/humble/Concepts/Basic/About-Interfaces.html) is an essential part of ROS 2 that allows developers to define what data to share between nodes. Using custom interfaces is possible with jros2 and easy to do.

jros2 supports generating Java classes from all ROS 2 interface file types (.msg, .srv, .action).

## Get started

Generating Java classes requires the jros2 Gradle Plugin to be applied to your project:

**settings.gradle.kts**
```gradle
pluginManagement {
   repositories {
      gradlePluginPortal()
   }
}
```

**build.gradle.kts**
```gradle
plugins {
    id("java")
    id("us.ihmc.jros2.generator") version "<VERSION>"
    [...]
}
```
Find the latest version of jros2Generator here: https://robotlabfiles.ihmc.us/repository/us/ihmc/jros2/generator/us.ihmc.jros2.generator.gradle.plugin

Create a new `jros2GenTask` Gradle Task in your project and configure it:

**build.gradle.kts**
```kotlin
tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(
        // Resolves to your_project_root/ros2_interfaces/my_interfaces
        // There should be a package.xml in this directory
        projectDir.resolve("ros2_interfaces").resolve("my_interfaces").absolutePath
    )

    // Generated files will go in the src/main/java source set
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }.toString()
}
```

## Advanced configuration

**CustomMessage.msg**
```
Point32 pos_3d
uint8 some_other_data
```

**build.gradle.kts**
```kotlin
tasks.register<jros2GenTask>("generateMyMessages") {
    packagePaths = listOf(
        // Resolves to your_project_root/ros2_interfaces/my_interfaces
        // There should be a package.xml in this directory
        projectDir.resolve("ros2_interfaces").resolve("my_interfaces").absolutePath
    )

    // Generated files will go in the src/main/java source set
    outputDir = sourceSets["main"].java.srcDirs.find { it.name == "java" }.toString()

    typeToClass = mapOf("Point32" to "com.example.MyPoint32Implementation")
}
```

**MyPoint32Implementation.java**
```java
// TODO:
```

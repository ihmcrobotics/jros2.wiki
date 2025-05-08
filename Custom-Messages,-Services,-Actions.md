Using [custom interfaces](https://docs.ros.org/en/humble/Concepts/Basic/About-Interfaces.html) is an essential part of ROS 2 that allows developers to define what data to share between ROS 2 nodes. Using custom interfaces is possible with jros2 and easy to do.

jros2 supports generating Java classes from all ROS 2 interface file types (.msg, .srv, .action).

## Get started

Generating Java classes requires the jros2 Gradle Plugin to be applied to your project:

**build.gradle.kts**
```
plugins {
    id("java")
    id("us.ihmc.jros2.generator")
    [...]
}
```

Create a new `jros2GenTask` Gradle Task in your project and configure it:

**build.gradle.kts**
```
tasks.register<jros2GenTask>("generateMyMessages") {
    // The directory of your ROS 2 package (should contain a package.xml file)
    packageDir = projectDir.resolve("my_pkg").absolutePath

    // The directory where jros2GenTask will copy the generated Java files
    outputDir = layout.buildDirectory.get().dir("my_pkg").toString()
}
```

## Advanced configuration

**CustomMessage.msg**
```
Point32 pos_3d
uint8 some_other_data
```

**build.gradle.kts**
```
tasks.register<jros2GenTask>("generateMyMessages") {
    packageDir = projectDir.resolve("my_pkg").absolutePath
    outputDir = layout.buildDirectory.get().dir("my_pkg").toString()

    typeToClass = mapOf("Point32" to "com.example.MyPoint32Implementation")
}
```

**MyPoint32Implementation.java**
```
// TODO:
```

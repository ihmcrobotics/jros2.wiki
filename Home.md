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

jros2 is the easiest way to use ROS 2 from Java. Create ROS 2 publishers, subscriptions in Java without installing ROS 2! Just add jros2 as a Maven or Gradle dependency to your project (replace jros2-version):

**Maven:**
```xml
<dependencies>
  <dependency>
    <groupId>us.ihmc</groupId>
    <artifactId>jros2</artifactId>
    <version>jros2-version</version>
  </dependency>
</dependencies>
```

**Gradle:**
```gradle
dependencies {
  implementation("us.ihmc:jros2:jros2-version")
}
```

jros2 works on:
- Linux
- Windows
- (soon) macOS
- (soon) Android
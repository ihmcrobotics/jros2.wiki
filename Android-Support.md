# Android Support

jros2 provides full Android support, allowing you to create ROS 2 nodes, publishers, and subscriptions directly in Android applications.

## Requirements

- **Android API Level**: Minimum SDK 26 (Android 8.0)
- **Architectures**: arm64-v8a (ARM 64-bit) and x86_64 (emulator)
- **Java Version**: Java 17 with core library desugaring

## Gradle Setup

Add jros2-android to your app's `build.gradle.kts`:

```kotlin
android {
    compileSdk = 35

    defaultConfig {
        minSdk = 26
        // ...
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
        isCoreLibraryDesugaringEnabled = true
    }

    packaging {
        resources {
            excludes += "/META-INF/LICENSE.md"
            excludes += "/META-INF/NOTICE.md"
        }
    }
}

dependencies {
    // Core library desugaring for Java 17 features
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")

    // jros2 Android library
    implementation("us.ihmc:jros2-android:1.1.996") // Replace with latest version
}
```

## Example: Publisher in Android Activity

Here's a complete example showing how to create a ROS 2 publisher in an Android Activity:

```java
package com.example.myapp;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;

import us.ihmc.jros2.ROS2Node;
import us.ihmc.jros2.ROS2Publisher;
import us.ihmc.jros2.ROS2Topic;

public class MainActivity extends AppCompatActivity {
    private ROS2Node ros2Node;
    private Thread publishThread;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Create ROS 2 node
        ros2Node = new ROS2Node("android_node");

        // Create topic and publisher
        ROS2Topic<example_interfaces.String> topic =
            new ROS2Topic<>("/android_topic", example_interfaces.String.class);
        ROS2Publisher<example_interfaces.String> publisher =
            ros2Node.createPublisher(topic);

        // Create message
        example_interfaces.String msg = new example_interfaces.String();

        // Start publishing thread
        publishThread = new Thread(() -> {
            while (!ros2Node.isClosed()) {
                msg.setData("Hello from Android " + System.currentTimeMillis());
                publisher.publish(msg);

                try {
                    Thread.sleep(100); // Publish at 10 Hz
                } catch (InterruptedException e) {
                    break;
                }
            }
        });
        publishThread.start();
    }

    @Override
    protected void onDestroy() {
        // Clean up ROS 2 resources
        if (ros2Node != null) {
            ros2Node.close();
        }

        // Wait for publish thread to finish
        if (publishThread != null) {
            try {
                publishThread.join(1000);
            } catch (InterruptedException e) {
                // Ignore
            }
        }

        super.onDestroy();
    }
}
```

## Example: Subscription in Android

Create a subscription to receive messages:

```java
ROS2Node node = new ROS2Node("android_subscriber");
ROS2Topic<std_msgs.String> topic = new ROS2Topic<>("/chatter", std_msgs.String.class);

node.createSubscription(topic, reader -> {
    std_msgs.String msg = reader.read();

    // Update UI on main thread
    runOnUiThread(() -> {
        textView.setText(msg.getData());
    });
});
```

## Android-Specific Considerations

### Threading
- ROS 2 callbacks run on background threads
- Use `runOnUiThread()` or handlers to update UI from callbacks
- Always create nodes and publishers/subscriptions off the main thread or in background threads for large operations

### Lifecycle Management
- Create ROS 2 nodes in `onCreate()` or `onStart()`
- Close nodes in `onDestroy()` or `onStop()` to free resources
- Use try-with-resources when possible

### Network Permissions
Add to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### WiFi Multicast
For UDP discovery to work on WiFi, you may need to acquire a multicast lock:

```java
WifiManager wifiManager = (WifiManager) getSystemService(Context.WIFI_SERVICE);
WifiManager.MulticastLock multicastLock = wifiManager.createMulticastLock("jros2_lock");
multicastLock.acquire();

// ... use jros2 ...

multicastLock.release();
```

Add permission to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
```

## Supported Features

All core jros2 features work on Android:
- ✅ ROS 2 nodes, publishers, subscriptions
- ✅ All standard ROS 2 message types
- ✅ Custom message types
- ✅ Quality of Service (QoS) profiles
- ✅ Intraprocess delivery
- ✅ AsyncROS2Node for high-performance publishing
- ✅ Statistics and monitoring

## Performance Tips

1. **Use AsyncROS2Node** for high-frequency publishing (>100 Hz)
2. **Reuse message objects** instead of creating new ones each time
3. **Enable intraprocess delivery** when communicating between nodes in the same process
4. **Adjust QoS profiles** based on your reliability and latency requirements

## Troubleshooting

### Native Library Loading Issues
If you see "UnsatisfiedLinkError", ensure:
- Your app supports arm64-v8a or x86_64 architectures
- Core library desugaring is enabled
- The jros2-android dependency is correctly added

### Discovery Issues
- Ensure WiFi multicast is enabled
- Check that both Android device and ROS 2 nodes are on the same network
- Verify domain ID matches (default is 0)
- Check firewall settings

### Gradle Build Issues
- Make sure Android Gradle Plugin is 8.0+
- Use Gradle 8.0+ (jros2 tested with Gradle 9.4.1)
- Ensure Java 17 is configured

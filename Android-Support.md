# Android Support

jros2 provides Android support via the `us.ihmc:jros2-android` AAR, allowing you to create ROS 2 nodes, publishers, and subscriptions directly in Android apps.

## Requirements

- **Android API Level**: Minimum SDK 26 (Android 8.0), Compile SDK 35
- **Architectures**: `arm64-v8a`, `armeabi-v7a`, and `x86_64` (64-bit libraries are aligned for 16 KB memory pages)
- **Java Version**: Java 17 with core library desugaring
- **Gradle**: 8.0+ (tested with Gradle 9.4.1)
- **Android Gradle Plugin**: 8.0+

The AAR already declares the `INTERNET`, `ACCESS_NETWORK_STATE`, and `CHANGE_WIFI_MULTICAST_STATE` permissions in its manifest and ships R8/ProGuard consumer rules, so minified release builds need no extra ProGuard rules for jros2.

## Gradle Setup

Add the IHMC repository in `settings.gradle.kts`:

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

Add `jros2-android` in your app's `build.gradle.kts`:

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
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
    implementation("us.ihmc:jros2-android:1.5.1") // Replace with latest version
}
```

## Wi-Fi Multicast Lock

Android Wi-Fi drivers frequently drop multicast packets used by DDS discovery unless the app holds a multicast lock. Use `ROS2Android.acquireMulticastLock(context)` while your nodes need to discover or be discovered over Wi-Fi:

```java
import us.ihmc.jros2.ROS2Node;
import us.ihmc.jros2.android.ROS2Android;

try (ROS2Android.MulticastLockHandle multicast = ROS2Android.acquireMulticastLock(context);
     ROS2Node node = new ROS2Node("phone_node"))
{
    // Create publishers and subscriptions
}
```

## Example: Publisher and Subscription in an Activity

```java
package com.example.myapp;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;

import us.ihmc.jros2.ROS2Node;
import us.ihmc.jros2.ROS2Publisher;
import us.ihmc.jros2.ROS2QoSProfile;
import us.ihmc.jros2.ROS2Topic;
import us.ihmc.jros2.android.ROS2Android;

public class MainActivity extends AppCompatActivity {
    private ROS2Android.MulticastLockHandle multicastLock;
    private ROS2Node ros2Node;
    private Thread publishThread;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        multicastLock = ROS2Android.acquireMulticastLock(this);
        ros2Node = new ROS2Node("android_node");

        ROS2Topic<std_msgs.String_> topic = new ROS2Topic<>("/chatter", std_msgs.String_.class);
        ROS2Publisher<std_msgs.String_> publisher = ros2Node.createPublisher(topic);

        // Subscriptions are RELIABLE by default; use SENSOR_DATA or BEST_EFFORT for best-effort publishers
        ros2Node.createSubscription(topic, reader -> {
            std_msgs.String_ msg = reader.read();
            runOnUiThread(() -> textView.setText(msg.getData()));
        }, ROS2QoSProfile.DEFAULT);

        std_msgs.String_ outgoing = new std_msgs.String_();
        publishThread = new Thread(() -> {
            while (!ros2Node.isClosed()) {
                outgoing.setData("Hello from Android " + System.currentTimeMillis());
                publisher.publish(outgoing);
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    break;
                }
            }
        });
        publishThread.start();
    }

    @Override
    protected void onDestroy() {
        if (ros2Node != null) {
            ros2Node.close();
        }
        if (multicastLock != null) {
            multicastLock.close();
        }
        if (publishThread != null) {
            try {
                publishThread.join(1000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        super.onDestroy();
    }
}
```

## Android-Specific Notes

- **Transport**: Without custom transports or an interface whitelist, jros2 uses UDPv4 only on Android (no shared-memory transport).
- **Threading**: Subscription callbacks run on background threads -- use `runOnUiThread(...)` for UI updates. If you configure `ROS_STATIC_PEERS` with hostnames, create the node off the main thread (DNS resolution runs on node creation) or use IPv4 addresses.
- **SROS2 / DDS-Security**: The bundled Android native libraries include DDS-Security. Copy your keystore into app storage and set the properties before creating nodes:
  ```java
  System.setProperty("ros.security.enable", "true");
  System.setProperty("ros.security.strategy", "Enforce");
  System.setProperty("ros.security.keystore", keystoreDir.getAbsolutePath());
  ```
  See [SROS2 Security](SROS2-Security) for details.
- **Performance**: Use `AsyncROS2Node` for high-rate publishing, reuse message objects with `reader.read(reusableMsg)`, and share one participant across nodes with `ROS2Context`.

## Troubleshooting

- **UnsatisfiedLinkError**: ensure your ABI filter includes `arm64-v8a`, `armeabi-v7a`, or `x86_64`, and core library desugaring is enabled.
- **Discovery issues**: hold `ROS2Android.acquireMulticastLock(context)`, verify both devices are on the same network and domain ID, and check router multicast/AP isolation settings (or configure `ROS_STATIC_PEERS`).

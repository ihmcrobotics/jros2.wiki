# SROS2 (DDS-Security)

jros2 supports ROS 2 security (SROS2 / DDS-Security: PKI-DH authentication, signed governance/permissions, and AES-GCM encryption), configured using standard `rcl` environment variables or Java system properties.

## Platform Support

- **Supported**: Linux (`x86_64`, `arm64`, `armhf`, `riscv64`), Linux musl (`x86_64`, `arm64`), and Android (`arm64-v8a`, `armeabi-v7a`, `x86_64`).
- **Not bundled**: macOS and Windows native libraries are built without DDS-Security. On macOS and Windows, `Enforce` throws `IllegalStateException` and `Permissive` logs a warning and runs unsecured.

## Setup

Create a keystore with ROS 2 (for example `ros2 security create_keystore` and `ros2 security create_enclave`), then configure the environment variables or system properties before creating nodes:

```bash
export ROS_SECURITY_ENABLE=true
export ROS_SECURITY_STRATEGY=Enforce
export ROS_SECURITY_KEYSTORE=~/sros2_keystore
```

```java
ROS2Node talker = new ROS2Node("talker", ROS2NodeOptions.defaults().enclave("/talker_listener/talker"));
ROS2Node listener = new ROS2Node("listener", ROS2NodeOptions.defaults().enclave("/talker_listener/listener"));
```

All SROS2 settings can also be passed as Java system properties (`ros.security.enable`, `ros.security.strategy`, `ros.security.keystore`, `ros.security.enclave.override`, `ros.security.log.file`, `ros.security.log.publish`, `ros.security.log.verbosity`) or in `jros2.properties` (`jros2.ros.security.*`).

## Enclaves and Strategies

- **Enclave**: defaults to `/`. Set per node/context via `ROS2NodeOptions.enclave("/my/enclave")`. `ROS_SECURITY_ENCLAVE_OVERRIDE` overrides the enclave directory lookup.
- **`Enforce`**: fails closed with `IllegalStateException` if the keystore or any required file is missing, or if the loaded native libraries lack DDS-Security.
- **`Permissive`** (default when `ROS_SECURITY_STRATEGY` is unset): logs a warning and falls back to running unsecured if security cannot be enabled.
- **Permissions**: keystore permissions must grant the ROS 2 domain ID, topic names (`rt/...`), service topics (`rq/...Request`, `rr/...Reply` when using services, parameters, or actions), and `ros_discovery_info`.

## ROS 2 Distro Interoperability

SROS2 interop is tested with **Humble**, **Jazzy**, **Kilted**, and **Lyrical**:
- **Humble** requires legacy certificate algorithm names. `JROS2_SECURITY_LEGACY_ALGORITHMS` defaults to `AUTO`, which automatically enables them when `ROS_DISTRO=humble` (you can also force `JROS2_SECURITY_LEGACY_ALGORITHMS=true` or `false`).
- **Foxy and Galactic** do not interoperate securely with Fast-DDS 3.

## Android

Copy the enclave files into app-private storage and configure the settings via `System.setProperty(...)` before constructing nodes:

```java
System.setProperty("ros.security.enable", "true");
System.setProperty("ros.security.strategy", "Enforce");
System.setProperty("ros.security.keystore", keystoreDir.getAbsolutePath());
```

## See Also

- [jros2 Settings](jros2-Settings)
- [Creating Nodes](Creating-Nodes)
- [Android Support](Android-Support)

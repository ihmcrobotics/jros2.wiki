# Large Messages and Shared Memory

Nodes on the same host exchange data over Fast-DDS's shared-memory (SHM) transport when intraprocess delivery is off. The publisher copies each message (in ~64 KB fragments) into its own SHM segment, and subscribers read from it.

Fast-DDS's default SHM segment is 512 KiB. Any message larger than 512 KiB (such as a 1 MB or 2.7 MB camera image) overflows that segment: `RELIABLE` subscriptions incur a ~10-25+ ms RTPS heartbeat/NACK repair delay, and `BEST_EFFORT` subscriptions drop the message.

jros2 configures a **4 MiB** shared-memory segment by default on desktop platforms, so messages up to ~4 MB are delivered without repair delays or best-effort loss.

## Configuring Segment Size

Set the segment size per node/context via `ROS2NodeOptions`:

```java
// 16 MiB segment for messages larger than 4 MB (recommend >= 1.25x largest message size)
ROS2Node node = new ROS2Node("camera", ROS2NodeOptions.defaults().shmSegmentSize(16L << 20));
```

Or globally via environment variable, system property, or `jros2.properties`:
- Environment variable: `JROS2_SHM_SEGMENT_SIZE=16M` (accepts bytes or binary suffixes like `4M`, `16MiB`)
- System property: `-Djros2.shm.segment.size=16M`
- `jros2.properties`: `jros2.shm.segment.size=16M`

To restore Fast-DDS's builtin transports (512 KiB segment), set `shmSegmentSize(0)` or `JROS2_SHM_SEGMENT_SIZE=0`. Setting `FASTDDS_BUILTIN_TRANSPORTS` (when no segment size is explicitly set) also keeps Fast-DDS's builtin transports.

Custom transports passed via `ROS2NodeOptions.transports(...)` are used as provided. On Android, jros2 uses UDPv4 only.

## Memory and Docker `/dev/shm`

- Each DDS participant allocates its SHM segment on creation (~4.2 MiB for a 4 MiB segment) and releases it on close. Nodes sharing a `ROS2Context` share one participant and one segment.
- On Linux, segments live in `/dev/shm`. If `/dev/shm` has less than twice the configured segment size free (for example in Docker's default 64 MB `/dev/shm`), jros2 logs a warning once and falls back to Fast-DDS's default 512 KiB segment. Pass `--shm-size=512m` (or larger) to `docker run`, or share participants via `ROS2Context`.
- On macOS (`/private/tmp/boost_interprocess`) and Windows (`C:\ProgramData\eprosima\fastdds_interprocess`), segments are disk-backed files.
- If a process is killed with `SIGKILL`, stale segments can be cleaned up with `fastdds shm clean`.
- For `KEEP_LAST` subscriptions on large-message topics, keep `depth` small: jros2 sets Fast-DDS's `allocated_samples` to the history depth.

## Interoperability with Native ROS 2 Nodes

- **jros2 publisher -> native ROS 2 subscriber**: works automatically without changes; the subscriber reads from the publisher's 4 MiB segment (Kilted and Lyrical share memory with Fast-DDS 3; Humble and Jazzy use Fast-DDS 2 and communicate over UDP).
- **Native ROS 2 publisher -> jros2 subscriber**: native nodes default to a 512 KiB SHM segment. To avoid repair delays or best-effort loss from a native Kilted/Lyrical publisher on the same host, give it a Fast-DDS XML profile (`FASTDDS_DEFAULT_PROFILES_FILE=large_shm.xml`) with a 4 MiB SHM transport:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<dds xmlns="http://www.eprosima.com">
  <profiles>
    <transport_descriptors>
      <transport_descriptor><transport_id>large_shm</transport_id><type>SHM</type><segment_size>4194304</segment_size></transport_descriptor>
      <transport_descriptor><transport_id>udp</transport_id><type>UDPv4</type></transport_descriptor>
    </transport_descriptors>
    <participant profile_name="large_shm_participant" is_default_profile="true">
      <rtps>
        <userTransports><transport_id>large_shm</transport_id><transport_id>udp</transport_id></userTransports>
        <useBuiltinTransports>false</useBuiltinTransports>
      </rtps>
    </participant>
  </profiles>
</dds>
```

- **Between hosts (UDP)**: raise Linux kernel socket receive buffers (`net.core.rmem_default` and `net.core.rmem_max`) on receiving hosts when sending multi-megabyte messages over UDP.

## See Also

- [Creating Nodes](Creating-Nodes)
- [jros2 Settings](jros2-Settings)
- [Intraprocess Delivery](Intraprocess-Delivery)

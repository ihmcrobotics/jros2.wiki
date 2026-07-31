## Thread affinity

Fast-DDS can pin threads to specific cores so related work stays warm in the CPU cache. Apple Silicon does not support that API, so setting affinity fails on M-series Macs.

jros2 1.5.0 and later ship Fast-DDS `3.6.2`, which skips affinity when the value is `0` on macOS ([eProsima/Fast-DDS#5962](https://github.com/eProsima/Fast-DDS/pull/5962)). That is the default in jros2, so you should not see affinity errors in normal use.

If you configure a non-zero affinity, it will still fail on Apple Silicon.

### Older versions

On jros2 1.4.0 and earlier (Fast-DDS 3.2.2), Fast-DDS tried to set affinity `0`, printed errors like the one below, and kept running:

```
2025-09-11 11:29:21.803 [SYSTEM Error] Problem to set affinity of thread with id [0x170c4b000,dds.shm.wdog] to value 0. Error 'Protocol family not supported' -> Function configure_current_thread_affinity
```

Upgrade to jros2 1.5.0 or later to stop those messages.

There was also an upstream hang when logging affinity failures; that was fixed in [eProsima/Fast-DDS#5524](https://github.com/eProsima/Fast-DDS/issues/5524) / [#5611](https://github.com/eProsima/Fast-DDS/pull/5611).

## References

https://developer.apple.com/forums/thread/699925

https://github.com/eProsima/Fast-DDS/issues/5524

https://github.com/eProsima/Fast-DDS/pull/5962

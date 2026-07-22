## Thread affinity

Fast-DDS can assign thread affinity so related Fast-DDS threads stay close in the CPU cache. Apple does not support this on M-series processors.

### Status (jros2 1.5.0+)

**Resolved for the default case.** jros2 1.5.0 ships Fast-DDS `3.6.2`, which skips setting affinity when the value is `0` on macOS ([eProsima/Fast-DDS#5962](https://github.com/eProsima/Fast-DDS/pull/5962)). The spam errors below should no longer appear.

An earlier hang/infinite-loop when logging affinity failures was also fixed upstream ([eProsima/Fast-DDS#5524](https://github.com/eProsima/Fast-DDS/issues/5524) / [#5611](https://github.com/eProsima/Fast-DDS/pull/5611)).

Non-zero affinity is still unsupported on Apple Silicon; that is not the default path in jros2.

### Older jros2 versions (≤ 1.4.0 / Fast-DDS 3.2.2)

On those versions Fast-DDS still tried to set affinity `0`, logged errors, and continued normally:

```
2025-09-11 11:29:21.803 [SYSTEM Error] Problem to set affinity of thread with id [0x170c4b000,dds.shm.wdog] to value 0. Error 'Protocol family not supported' -> Function configure_current_thread_affinity
```

Upgrade to jros2 1.5.0+ to avoid these messages.

## References

https://developer.apple.com/forums/thread/699925

https://github.com/eProsima/Fast-DDS/issues/5524

https://github.com/eProsima/Fast-DDS/pull/5962

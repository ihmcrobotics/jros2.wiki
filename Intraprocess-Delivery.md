From the [Fast-DDS documentation (3.6.2)](https://fast-dds.docs.eprosima.com/en/v3.6.2/fastdds/transport/intraprocess.html):
> eProsima Fast DDS allows to speed up communications between entities within the same process by avoiding any of the overhead involved in the transport layer. Instead, the [Publisher](https://fast-dds.docs.eprosima.com/en/v3.6.2/fastdds/dds_layer/publisher/publisher/publisher.html) directly calls the reception functions of the [Subscriber](https://fast-dds.docs.eprosima.com/en/v3.6.2/fastdds/dds_layer/subscriber/subscriber/subscriber.html). This not only avoids the copy or send operations of the transport, but also ensures the message is received by the Subscriber, avoiding the acknowledgement mechanism.

## How jros2 Uses Intraprocess Delivery

When enabled, jros2 configures Fast-DDS in `USER_DATA_ONLY` mode:
- **User data** between endpoints in the same process skips the transports: `publish()` hands the message directly to matching in-process subscriptions, and inline callbacks run on the publishing thread (or the publish thread of an `AsyncROS2Node`).
- **Discovery** still goes over the transports, just like between separate processes. Creating an endpoint does not guarantee an immediate match when it returns, so call `waitForSubscription()` or `waitForPublisher()` before sending messages that must arrive. Using `USER_DATA_ONLY` instead of `FULL` avoids discovery deadlocks when callbacks create endpoints.

## Benefits
- Lowest latency between nodes in the same process
- Zero transport overhead (large messages such as images are handed directly to subscriptions without extra copies)

## Caveats
- **`publish()` blocks while inline callbacks run** (unless the receiving node uses a `callbackExecutor` or the publisher is an `AsyncROS2Publisher`). Creating an endpoint (publisher, subscription, service, client, or action) on either the receiving or publishing participant from such an inline callback throws `IllegalStateException` to avoid Fast-DDS deadlocks; use a `callbackExecutor` if a callback must create endpoints on those participants.
- **Process-wide setting**: intraprocess delivery is read once when jros2 loads and applies to every participant in the JVM; it cannot be toggled per node.
- Services, parameters, and actions also work with intraprocess delivery enabled.

**Intraprocess delivery is disabled by default** (except when the `GITHUB_ACTIONS` environment variable is set) so `publish()` does not block unexpectedly in control loops.

## Enable / Disable

Settings are read in priority order (see [jros2 Settings](jros2-Settings)):
1. Java system property: `-Dfastdds.intraprocess.delivery=true`
2. Environment variable: `FASTDDS_INTRAPROCESS_DELIVERY=true` (the legacy misspelled `FASTDDS_INRAPROCESS_DELIVERY` is still checked as a fallback if the correct name is unset)
3. `jros2.properties`: `jros2.fastdds.intraprocess.delivery=true`

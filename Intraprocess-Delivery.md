From the Fast-DDS documentation (3.2.2)
>Prosima Fast DDS allows to speed up communications between entities within the same process by avoiding any of the overhead involved in the transport layer. Instead, the [Publisher](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/dds_layer/publisher/publisher/publisher.html#dds-layer-publisher-publisher) directly calls the reception functions of the [Subscriber](https://fast-dds.docs.eprosima.com/en/v3.2.2/fastdds/dds_layer/subscriber/subscriber/subscriber.html#dds-layer-subscriber-subscriber). This not only avoids the copy or send operations of the transport, but also ensures the message is received by the Subscriber, avoiding the acknowledgement mechanism.

Benefits:
- Low latency
- Low overhead
- Large data (think color or depth images) is immediately handed to the subscriptions without extra memory copies

Caveats:
- **The publish() method will block for as long as the subscription takes to process the data!**
  - Very bad for high frequency loops (e.g. robot control, UI rendering, etc.)



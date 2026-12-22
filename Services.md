# Services

Services provide synchronous-style request/response RPC over ROS 2, compatible with `rclcpp`, `rclpy`, and `ros2 service` CLI tools.

On the wire, a service named `/add_two_ints` uses DDS topics `rq/add_two_intsRequest` and `rr/add_two_intsReply` with RTPS `related_sample_identity` correlation and RIHS01 `typehash` / `sertypehash` endpoint user data.

## Service Types

Generated `.srv` interfaces expose a static `TYPE` descriptor (a `ROS2ServiceType<Req, Res>`) that pairs the request and response classes with the service's RIHS01 hash:

- `example_interfaces.AddTwoInts.TYPE`
- `std_srvs.Empty.TYPE`, `std_srvs.SetBool.TYPE`, `std_srvs.Trigger.TYPE`
- `rcl_interfaces.ListParameters.TYPE`, `GetParameters.TYPE`, `SetParameters.TYPE`, etc.

You can also pass `(Request.class, Response.class)` directly to `createService` / `createClient`, or construct `new ROS2ServiceType<>(Req.class, Res.class)`.

## Creating a Service Server

```java
import example_interfaces.AddTwoInts;
import example_interfaces.AddTwoInts_Request;
import example_interfaces.AddTwoInts_Response;
import us.ihmc.jros2.ROS2Node;
import us.ihmc.jros2.ROS2Service;

try (ROS2Node node = new ROS2Node("add_server"))
{
    ROS2Service<AddTwoInts_Request, AddTwoInts_Response> service =
        node.createService("/add_two_ints", AddTwoInts.TYPE, (request, response) ->
        {
            response.setSum(request.getA() + request.getB());
        });

    // Keep node alive while serving requests
}
```

- Service names follow ROS 2 naming rules: relative names resolve against the node namespace and `~` expands to the node's fully qualified name.
- `request` and `response` instances passed to `ROS2ServiceCallback` are reused across calls. Copy any data you need to keep after the callback returns.
- `response` is reset to a fresh default instance before each callback invocation.
- If the callback throws an exception, it is logged and no reply is sent.
- Service callbacks run on the subscription's callback thread (the Fast-DDS receive thread, or the node's `callbackExecutor` if configured). Keep callbacks short and non-blocking; for long-running work, use [Actions](Actions).

## Creating a Service Client

```java
import example_interfaces.AddTwoInts;
import example_interfaces.AddTwoInts_Request;
import example_interfaces.AddTwoInts_Response;
import us.ihmc.jros2.ROS2Client;
import us.ihmc.jros2.ROS2Node;

import java.util.concurrent.TimeUnit;

try (ROS2Node node = new ROS2Node("add_client"))
{
    ROS2Client<AddTwoInts_Request, AddTwoInts_Response> client =
        node.createClient("/add_two_ints", AddTwoInts.TYPE);

    if (!client.waitForService(5000))
    {
        throw new IllegalStateException("Service not available");
    }

    AddTwoInts_Request request = new AddTwoInts_Request();
    request.setA(17);
    request.setB(25);

    AddTwoInts_Response response = client.sendRequest(request).get(5, TimeUnit.SECONDS);
    System.out.println("Sum: " + response.getSum());
}
```

- `waitForService(timeoutMs)` waits until both the request writer and response reader match a server (passing `0` checks immediately without waiting). `isServiceAvailable()` checks the current match state.
- `sendRequest(request)` returns a `CompletableFuture<Res>`. Always bound waits with a timeout (for example `get(timeout, unit)`) because a crashed or throwing server will not reply.
- Multiple clients and concurrent in-flight requests are supported; each client filters replies by its response reader GUID and request sequence number.
- Closing a client (via `node.destroyClient(client)` or `node.close()`) cancels all pending futures with `CancellationException`.

## QoS

Services and clients default to `ROS2QoSProfile.SERVICES_DEFAULT` (`KEEP_LAST(10)`, `RELIABLE`, `VOLATILE`). Pass a custom `ROS2QoSProfile` as the last argument to `createService` or `createClient` if you need a larger history depth (for example, high bursts of concurrent requests) or other settings.

## Lifecycle and Graph Visibility

- Services and clients are announced on `ros_discovery_info`, so they appear in `ros2 node info`, `ros2 service list -t`, and `ros2 service info`.
- `node.getServices()` and `node.getClients()` return snapshots of active services and clients (their underlying request/response endpoints are not included in `node.getPublishers()` or `node.getSubscriptions()`).
- Destroy them early with `node.destroyService(service)` or `node.destroyClient(client)`, or let `node.close()` clean them up.
- Services and clients work on both `ROS2Node` and `AsyncROS2Node`, and with [Intraprocess Delivery](Intraprocess-Delivery) enabled or disabled.
- Services require ABI v3 native libraries (bundled for all supported platforms).

## See Also

- [Parameters](Parameters)
- [Actions](Actions)
- [Custom Messages, Services, Actions](Custom-Messages,-Services,-Actions)
- [Creating Nodes](Creating-Nodes)

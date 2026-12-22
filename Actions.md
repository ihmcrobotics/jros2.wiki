# Actions

Actions handle long-running, cancelable tasks with periodic feedback, compatible with `rclcpp_action`, `rclpy.action`, and `ros2 action` CLI tools.

An action named `/fibonacci` exposes the standard ROS 2 sub-endpoints under `/fibonacci/_action/`:
- Services (`ROS2QoSProfile.SERVICES_DEFAULT`): `send_goal`, `cancel_goal`, `get_result`
- Topics: `feedback` (`ROS2QoSProfile.DEFAULT`) and `status` (`ROS2QoSProfile.ACTION_STATUS_DEFAULT`: `KEEP_LAST(1)`, `RELIABLE`, `TRANSIENT_LOCAL`)

## Action Types

Generated `.action` interfaces expose a static `TYPE` descriptor (a `ROS2ActionType<Goal, Result, Feedback>`), for example `example_interfaces.Fibonacci.TYPE` and `tf2_msgs.LookupTransform.TYPE`. See [Custom Messages, Services, Actions](Custom-Messages,-Services,-Actions) to generate your own `.action` types.

## Creating an Action Server

Implement `ROS2ActionServerCallbacks<Goal, Result, Feedback>`:
- `handleGoal(UUID goalId, Goal goal)`: accept (`ACCEPT_AND_EXECUTE` or `ACCEPT_AND_DEFER`) or `REJECT`. Defaults to `ACCEPT_AND_EXECUTE`. Runs on the service callback thread; keep it fast.
- `handleCancel(ROS2ServerGoalHandle goalHandle)`: return `ROS2CancelResponse.ACCEPT` or `REJECT`. Defaults to `ACCEPT`.
- `handleAccepted(ROS2ServerGoalHandle goalHandle)`: executes the goal on an action server worker thread, so blocking work is safe here.

```java
import example_interfaces.Fibonacci;
import example_interfaces.Fibonacci_Feedback;
import example_interfaces.Fibonacci_Goal;
import example_interfaces.Fibonacci_Result;
import us.ihmc.jros2.*;

import java.util.UUID;

try (ROS2Node node = new ROS2Node("fib_server"))
{
    ROS2ActionServer<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback> server =
        node.createActionServer("/fibonacci", Fibonacci.TYPE,
            new ROS2ActionServerCallbacks<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback>()
            {
                @Override
                public ROS2GoalResponse handleGoal(UUID goalId, Fibonacci_Goal goal)
                {
                    return goal.getOrder() < 0 ? ROS2GoalResponse.REJECT : ROS2GoalResponse.ACCEPT_AND_EXECUTE;
                }

                @Override
                public ROS2CancelResponse handleCancel(ROS2ServerGoalHandle<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback> handle)
                {
                    return ROS2CancelResponse.ACCEPT;
                }

                @Override
                public void handleAccepted(ROS2ServerGoalHandle<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback> handle)
                {
                    int order = handle.getGoal().getOrder();
                    Fibonacci_Feedback feedback = new Fibonacci_Feedback();
                    if (order > 0) feedback.getSequence().add(0);
                    if (order > 1) feedback.getSequence().add(1);
                    handle.publishFeedback(feedback);

                    for (int i = 2; i < order; ++i)
                    {
                        if (handle.isCanceling())
                        {
                            Fibonacci_Result res = new Fibonacci_Result();
                            res.getSequence().set(feedback.getSequence());
                            handle.canceled(res);
                            return;
                        }
                        int next = feedback.getSequence().get(i - 1) + feedback.getSequence().get(i - 2);
                        feedback.getSequence().add(next);
                        handle.publishFeedback(feedback);
                    }

                    Fibonacci_Result result = new Fibonacci_Result();
                    result.getSequence().set(feedback.getSequence());
                    handle.succeed(result);
                }
            });
}
```

If you accept all goals and cancellations with default behavior, you can pass a lambda for `handleAccepted`:

```java
node.createActionServer("/fibonacci", Fibonacci.TYPE, handle -> {
    // execute goal and call handle.succeed(result) / handle.abort(result)
});
```

### Goal State Machine

Server goal handles follow the `rcl_action` state machine (`ROS2GoalStatus`):
- `ACCEPT_AND_DEFER` starts in `ACCEPTED`; call `handle.execute()` to enter `EXECUTING`.
- `ACCEPT_AND_EXECUTE` starts directly in `EXECUTING`.
- From `EXECUTING` (or `CANCELING`), call `handle.succeed(result)` or `handle.abort(result)`.
- From `CANCELING`, call `handle.canceled(result)`.
- Invalid transitions throw `IllegalStateException`.
- Finished goals are retained for 10 seconds by default so late `get_result` calls still succeed; adjust with `server.setResultTimeout(duration, unit)`.

## Creating an Action Client

```java
import example_interfaces.Fibonacci;
import example_interfaces.Fibonacci_Feedback;
import example_interfaces.Fibonacci_Goal;
import example_interfaces.Fibonacci_Result;
import us.ihmc.jros2.*;

import java.util.concurrent.TimeUnit;

try (ROS2Node node = new ROS2Node("fib_client"))
{
    ROS2ActionClient<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback> client =
        node.createActionClient("/fibonacci", Fibonacci.TYPE);

    if (!client.waitForActionServer(5000))
    {
        throw new IllegalStateException("Action server not available");
    }

    Fibonacci_Goal goal = new Fibonacci_Goal();
    goal.setOrder(6);

    ROS2ClientGoalHandle<Fibonacci_Goal, Fibonacci_Result, Fibonacci_Feedback> handle =
        client.sendGoal(goal, (goalHandle, feedback) ->
        {
            System.out.println("Progress length: " + feedback.getSequence().size());
        }).get(5, TimeUnit.SECONDS);

    if (!handle.isAccepted())
    {
        System.out.println("Goal rejected");
        return;
    }

    ROS2ActionResult<Fibonacci_Result> actionResult =
        handle.getResultFuture().get(10, TimeUnit.SECONDS);
    System.out.println("Status: " + actionResult.getStatus());
    System.out.println("Sequence size: " + actionResult.getResult().getSequence().size());
}
```

### Readiness and Cancellation

- `waitForActionServer(timeoutMs)` and `isActionServerReady()` verify all five endpoints (`send_goal`, `cancel_goal`, `get_result`, `feedback`, and `status`), matching `rcl_action_server_is_available`.
- Cancel a single goal with `handle.cancel()` (or `client.cancelGoal(handle)`), all active goals with `client.cancelAllGoals()`, or goals accepted at or before a timestamp with `client.cancelGoalsBefore(stampNanos)`.
- Closing an action client (via `node.destroyActionClient(client)` or `node.close()`) cancels all in-flight goal result futures with `CancellationException`.

## Lifecycle and CLI Interop

- Action servers and clients appear in `ros2 node info`, `ros2 action list -t`, and `ros2 action info`.
- Destroy them early with `node.destroyActionServer(server)` or `node.destroyActionClient(client)`, or let `node.close()` clean them up.
- Action servers and clients work on both `ROS2Node` and `AsyncROS2Node`.

```bash
ros2 action list -t
ros2 action send_goal --feedback /fibonacci example_interfaces/action/Fibonacci "{order: 6}"
```

## See Also

- [Services](Services)
- [Custom Messages, Services, Actions](Custom-Messages,-Services,-Actions)
- [Creating Nodes](Creating-Nodes)

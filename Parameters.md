# Parameters

Every `ROS2Node` supports ROS 2 parameters following `rclcpp` semantics, including the standard `rcl_interfaces` parameter services and `/parameter_events` topic for interop with `ros2 param`, `rclcpp`, and `rclpy`.

Parameter services and the `/parameter_events` publisher start lazily on the first `declareParameter(...)` call, so nodes that do not use parameters incur no extra DDS endpoints.

## Declaring, Reading, and Setting Parameters

```java
import us.ihmc.jros2.ROS2Node;
import us.ihmc.jros2.ROS2NodeOptions;
import us.ihmc.jros2.ROS2Parameter;
import us.ihmc.jros2.ROS2ParameterDescriptor;
import us.ihmc.jros2.ROS2SetParametersResult;

try (ROS2Node node = new ROS2Node("controller", ROS2NodeOptions.defaults().namespace("/robot")))
{
    node.declareParameter("rate_hz", 100);
    node.declareParameter("gain.p", 1.5,
        ROS2ParameterDescriptor.DEFAULT
            .withDescription("Proportional gain")
            .withAdditionalConstraints(">= 0"));
    node.declareParameter("robot_name", "atlas",
        ROS2ParameterDescriptor.DEFAULT.withReadOnly(true));
    node.declareParameter("mode", "idle",
        ROS2ParameterDescriptor.DEFAULT.withDynamicTyping(true));

    int rate = node.getParameter("rate_hz").asInt();
    double kp = node.getParameter("gain.p").asDouble();

    ROS2SetParametersResult result = node.setParameter("gain.p", 2.0);
    if (!result.isSuccessful())
    {
        System.err.println("Rejected: " + result.getReason());
    }
}
```

## Supported Value Types

`ROS2Parameter.of(name, value)` and `declareParameter` / `setParameter` map Java values to `ROS2ParameterType`:

| `ROS2ParameterType` | Accepted Java Inputs | Typed Accessor |
|---|---|---|
| `NOT_SET` | `null` | (none) |
| `BOOL` | `Boolean` | `asBoolean()` |
| `INTEGER` | `Long`, `Integer`, `Short`, `Byte` | `asLong()`, `asInt()` |
| `DOUBLE` | `Double`, `Float` | `asDouble()` |
| `STRING` | `String`, `CharSequence` | `asString()` |
| `BYTE_ARRAY` | `byte[]` | `asByteArray()` |
| `BOOL_ARRAY` | `boolean[]`, `List<Boolean>` | `asBooleanArray()` |
| `INTEGER_ARRAY` | `long[]`, `int[]`, homogeneous integer `List` | `asLongArray()` |
| `DOUBLE_ARRAY` | `double[]`, `float[]`, homogeneous float/double `List` | `asDoubleArray()` |
| `STRING_ARRAY` | `String[]` (no null elements), `List<? extends CharSequence>` | `asStringArray()` |

Empty `List` inputs throw `IllegalArgumentException` because the element type cannot be inferred; pass a typed array (such as `new long[0]`) for an empty array parameter. Arrays are defensively copied on construction and access.

## Descriptors and Typing Rules

`ROS2ParameterDescriptor` is immutable and built from `ROS2ParameterDescriptor.DEFAULT`:
- `withDescription(String)`: shown by `ros2 param describe`.
- `withAdditionalConstraints(String)`: human-readable constraint text shown by `ros2 param describe`.
- `withReadOnly(boolean)`: prevents modifying or undeclaring the parameter after declaration.
- `withDynamicTyping(boolean)`: allows changing the parameter's type or undeclaring it (either via `node.undeclareParameter(name)` or by setting it to `null` / `NOT_SET`).

By default (`readOnly = false`, `dynamicTyping = false`), parameters are statically typed: changing a parameter to a different type or setting it to `null` fails.

## Validation Callbacks and Atomic Updates

Register callbacks with `node.addOnSetParametersCallback(ROS2ParameterCallback)` to validate or react to parameter declarations and updates (both local and remote):

```java
ROS2ParameterCallback validator = proposed ->
{
    for (ROS2Parameter param : proposed)
    {
        if (param.getName().equals("gain.p") && param.asDouble() < 0.0)
        {
            return ROS2SetParametersResult.failure("gain.p must be >= 0");
        }
    }
    return ROS2SetParametersResult.SUCCESS;
};

node.addOnSetParametersCallback(validator);

// Atomic update: either all parameters succeed or none are applied
ROS2SetParametersResult res = node.setParameters(Arrays.asList(
    ROS2Parameter.of("rate_hz", 200),
    ROS2Parameter.of("gain.p", -1.0)
));
// res.isSuccessful() == false; rate_hz stays 100

node.removeOnSetParametersCallback(validator);
```

Callbacks run before values are stored. If a callback returns a failure, returns `null`, or throws a `RuntimeException`, the update is rejected without modifying any parameter.

## Remote Services and Events

Once a node declares its first parameter, it exposes the six standard parameter services under `<fully_qualified_node_name>/` with `ROS2QoSProfile.PARAMETERS` (`KEEP_LAST(1000)`, `RELIABLE`, `VOLATILE`):
- `list_parameters` (`rcl_interfaces/srv/ListParameters`, supporting prefix and `.` depth filtering)
- `get_parameters` (`rcl_interfaces/srv/GetParameters`)
- `get_parameter_types` (`rcl_interfaces/srv/GetParameterTypes`)
- `set_parameters` (`rcl_interfaces/srv/SetParameters`, per-parameter results)
- `set_parameters_atomically` (`rcl_interfaces/srv/SetParametersAtomically`)
- `describe_parameters` (`rcl_interfaces/srv/DescribeParameters`)

Changes, declarations, and deletions publish `rcl_interfaces/msg/ParameterEvent` messages on `/parameter_events` with `ROS2QoSProfile.PARAMETER_EVENTS`.

Standard ROS 2 CLI tools work directly against jros2 nodes:

```bash
ros2 param list /robot/controller
ros2 param get /robot/controller gain.p
ros2 param describe /robot/controller gain.p
ros2 param set /robot/controller gain.p 2.5
```

## See Also

- [Services](Services)
- [Creating Nodes](Creating-Nodes)

# Error Codes Reference

This document provides a complete reference of all error codes in the enhanced rclcpp exception system.

## Error Code Format

Error codes are 32-bit unsigned integers organized by category:

```
Category Range    Description
-----------------------------------------
0                 Unknown/Generic
1000-1999         Node errors
2000-2999         Topic errors
3000-3999         Service errors
4000-4999         Parameter errors
5000-5999         QoS errors
6000-6999         Executor errors
7000-7999         Timer errors
8000-8999         Action errors
9000-9999         Internal errors
```

## Severity Levels

| Level | Value | Description |
|-------|-------|-------------|
| UNKNOWN | 0 | Unknown or unclassified error |
| INFO | 1 | Informational, may not require action |
| WARNING | 2 | Potential issue, operation may succeed |
| ERROR | 3 | Operation failed, recoverable |
| FATAL | 4 | Operation failed, unrecoverable |

## Node Errors (1000-1999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 1001 | NODE_NAME_INVALID | Node name does not meet naming requirements | Invalid characters, starting with number |
| 1002 | NODE_NAMESPACE_INVALID | Namespace is invalid | Missing leading slash, invalid characters |
| 1003 | NODE_INIT_FAILED | Node initialization failed | RCL/RMW errors, context not initialized |
| 1004 | NODE_ALREADY_EXISTS | A node with this name already exists | Duplicate node creation |
| 1005 | NODE_NOT_FOUND | Specified node was not found | Node destroyed or never created |
| 1006 | NODE_NAME_EMPTY | Node name is empty | Empty string passed as node name |
| 1007 | NODE_NAME_RESERVED | Node name uses reserved prefix | Name starts with underscore (reserved) |

### Node Name Rules

Valid node names must:
- Start with a letter or underscore (but not double underscore)
- Contain only alphanumeric characters and single underscores
- Not start with a number
- Not be empty

Examples:
- Valid: `my_node`, `sensor_1`, `_internal`
- Invalid: `123_node`, `my node`, `my-node`

## Topic Errors (2000-2999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 2001 | TOPIC_NAME_INVALID | Topic name is invalid | Invalid characters, empty name |
| 2002 | TOPIC_NOT_AVAILABLE | Topic is not available | No publishers for the topic |
| 2003 | PUBLISHER_CREATION_FAILED | Failed to create publisher | RMW errors, invalid QoS |
| 2004 | SUBSCRIBER_CREATION_FAILED | Failed to create subscriber | RMW errors, invalid QoS |
| 2005 | TOPIC_ALREADY_EXISTS | Topic already registered | Duplicate registration |
| 2006 | TOPIC_TYPE_MISMATCH | Message type doesn't match | Wrong message type for topic |
| 2007 | TOPIC_NAME_EMPTY | Topic name is empty | Empty string passed |

### Topic Name Rules

Valid topic names must:
- Start with a letter (after any leading slashes)
- Contain only alphanumeric characters, underscores, and forward slashes
- Use forward slashes only for namespace separation

Examples:
- Valid: `/chatter`, `/robot/sensor/data`, `image_raw`
- Invalid: `/123topic`, `/my topic`, `/my-topic`

## Service Errors (3000-3999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 3001 | SERVICE_NAME_INVALID | Service name is invalid | Same rules as topics |
| 3002 | SERVICE_NOT_AVAILABLE | Service is not available | Server not running |
| 3003 | SERVICE_CREATION_FAILED | Failed to create service | RMW errors |
| 3004 | CLIENT_CREATION_FAILED | Failed to create client | RMW errors |
| 3005 | SERVICE_CALL_FAILED | Service call failed | Server error during call |
| 3006 | SERVICE_TIMEOUT | Service call timed out | Server unresponsive |
| 3007 | SERVICE_TYPE_MISMATCH | Service type doesn't match | Wrong service type |

### Troubleshooting Service Errors

```bash
# Check if service is available
ros2 service list

# Check service type
ros2 service type /my_service

# Call service manually
ros2 service call /my_service std_srvs/srv/Empty
```

## Parameter Errors (4000-4999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 4001 | PARAMETER_NOT_DECLARED | Parameter was not declared | Missing declare_parameter() |
| 4002 | PARAMETER_TYPE_MISMATCH | Parameter type doesn't match | Wrong template type in get |
| 4003 | PARAMETER_READ_ONLY | Parameter is read-only | Attempting to set read-only param |
| 4004 | PARAMETER_INVALID_VALUE | Parameter value is invalid | Constraint violation |
| 4005 | PARAMETER_ALREADY_DECLARED | Parameter already declared | Duplicate declaration |
| 4006 | PARAMETER_NAME_INVALID | Parameter name is invalid | Invalid characters |
| 4007 | PARAMETER_RANGE_VIOLATION | Value out of range | Value outside allowed bounds |

### Correct Parameter Usage

```cpp
// Declare parameter with default value
node->declare_parameter("max_speed", 10.0);

// Get parameter (after declaration)
double speed = node->get_parameter("max_speed").as_double();

// Or use get_parameter_or for safe access
double speed = node->get_parameter_or("max_speed", 10.0);
```

## QoS Errors (5000-5999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 5001 | QOS_INCOMPATIBLE | QoS settings incompatible | Pub/sub QoS mismatch |
| 5002 | QOS_RELIABILITY_MISMATCH | Reliability mismatch | Reliable vs best effort |
| 5003 | QOS_DURABILITY_MISMATCH | Durability mismatch | Transient local vs volatile |
| 5004 | QOS_DEADLINE_MISSED | QoS deadline missed | Message not received in time |
| 5005 | QOS_LIVELINESS_LOST | Liveliness assertion failed | Publisher not asserting |
| 5006 | QOS_INVALID_PROFILE | Invalid QoS profile | Unknown profile name |

### QoS Compatibility Rules

| Publisher | Subscriber | Compatible? |
|-----------|------------|-------------|
| RELIABLE | RELIABLE | Yes |
| RELIABLE | BEST_EFFORT | Yes |
| BEST_EFFORT | RELIABLE | No |
| BEST_EFFORT | BEST_EFFORT | Yes |

### QoS Troubleshooting

```bash
# Check QoS settings
ros2 topic info /my_topic --verbose
```

## Executor Errors (6000-6999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 6001 | EXECUTOR_NODE_ALREADY_ADDED | Node already added | Double add_node() call |
| 6002 | EXECUTOR_CALLBACK_ERROR | Callback execution error | Exception in callback |
| 6003 | EXECUTOR_SPIN_ERROR | Spin operation error | Invalid executor state |
| 6004 | EXECUTOR_INVALID_STATE | Invalid executor state | Executor not ready |
| 6005 | CALLBACK_GROUP_ERROR | Callback group error | Wrong group type |

### Callback Group Types

- **MutuallyExclusive**: Only one callback runs at a time
- **Reentrant**: Multiple callbacks can run simultaneously

## Timer Errors (7000-7999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 7001 | TIMER_CREATION_FAILED | Failed to create timer | Invalid period, RCL error |
| 7002 | TIMER_CANCELLED | Timer was cancelled | Timer destroyed or cancelled |
| 7003 | TIMER_INVALID_PERIOD | Invalid timer period | Negative or zero period |

## Action Errors (8000-8999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 8001 | ACTION_SERVER_ERROR | Action server error | Server-side failure |
| 8002 | ACTION_CLIENT_ERROR | Action client error | Client-side failure |
| 8003 | ACTION_GOAL_REJECTED | Goal was rejected | Server rejected goal |
| 8004 | ACTION_CANCELLED | Action was cancelled | Client cancelled action |

## Internal Errors (9000-9999)

| Code | Name | Description | Common Causes |
|------|------|-------------|---------------|
| 9001 | RCL_ERROR | Error from RCL layer | Low-level RCL failure |
| 9002 | RMW_ERROR | Error from RMW layer | Middleware failure |
| 9003 | ALLOCATION_FAILED | Memory allocation failed | Out of memory |
| 9004 | INTERNAL_ERROR | Internal error | Bug or unexpected state |

## Using Error Codes Programmatically

```cpp
#include "rclcpp/exceptions/error_codes.hpp"

using namespace rclcpp::exceptions;

// Get category from code
ErrorCategory cat = get_error_category(ErrorCode::NODE_NAME_INVALID);
// cat == ErrorCategory::NODE

// Get severity
ErrorSeverity sev = get_error_severity(ErrorCode::ALLOCATION_FAILED);
// sev == ErrorSeverity::FATAL

// Get human-readable name
std::string name = get_error_code_name(ErrorCode::PARAMETER_NOT_DECLARED);
// name == "PARAMETER_NOT_DECLARED"

// Get description
std::string desc = get_error_code_description(ErrorCode::SERVICE_TIMEOUT);
// desc == "Service call timed out"

// Check category membership
bool is_node_error = is_error_in_category(
  ErrorCode::NODE_NAME_INVALID, ErrorCategory::NODE);
// is_node_error == true
```

## Error Handling by Category

```cpp
try {
  // ... code that might throw
} catch (const rclcpp::exceptions::RclcppException& e) {
  switch (e.error_category()) {
    case ErrorCategory::NODE:
      // Handle node errors
      break;
    case ErrorCategory::PARAMETER:
      // Handle parameter errors
      break;
    case ErrorCategory::QOS:
      // Handle QoS errors
      break;
    default:
      // Handle other errors
      break;
  }
}
```

## Adding New Error Codes

When adding new error codes:

1. Choose the appropriate category range
2. Use the next available number in that range
3. Add the code to the `ErrorCode` enum in `error_codes.hpp`
4. Add name mapping in `get_error_code_name()`
5. Add description in `get_error_code_description()`
6. Update this documentation

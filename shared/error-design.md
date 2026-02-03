# Error Message Design Specification

## Overview

This document specifies the design for enhanced error messages in rclcpp, including the exception hierarchy, error code system, and suggestion format.

## Design Principles

1. **Backward Compatibility**: Existing code catching std::exception continues to work
2. **Progressive Enhancement**: More information available when needed
3. **Thread Safety**: All exception classes are thread-safe
4. **Zero-cost Abstraction**: No overhead when not using enhanced features
5. **Clarity**: Error messages should be understandable by beginners

## Error Code System

### Code Structure

Error codes are 32-bit unsigned integers with the following structure:

```
XYYY_ZZZZ
│││  ││││
│││  └┴┴┴─ Specific error (0000-9999)
│└┴────── Category (00-99)
└──────── Severity (0-9)
```

### Severity Levels

| Code | Level | Description |
|------|-------|-------------|
| 0 | UNKNOWN | Unknown or unclassified error |
| 1 | INFO | Informational, may not require action |
| 2 | WARNING | Potential issue, operation may succeed |
| 3 | ERROR | Operation failed, recoverable |
| 4 | FATAL | Operation failed, unrecoverable |

### Categories

| Range | Category | Description |
|-------|----------|-------------|
| 1000-1999 | NODE | Node-related errors |
| 2000-2999 | TOPIC | Topic and publisher/subscriber errors |
| 3000-3999 | SERVICE | Service-related errors |
| 4000-4999 | PARAMETER | Parameter handling errors |
| 5000-5999 | QOS | Quality of Service errors |
| 6000-6999 | EXECUTOR | Executor and callback errors |
| 7000-7999 | TIMER | Timer-related errors |
| 8000-8999 | ACTION | Action-related errors |
| 9000-9999 | INTERNAL | Internal/system errors |

### Specific Error Codes

#### Node Errors (1000-1999)

| Code | Name | Description |
|------|------|-------------|
| 1001 | NODE_NAME_INVALID | Node name does not meet naming requirements |
| 1002 | NODE_NAMESPACE_INVALID | Namespace is invalid |
| 1003 | NODE_INIT_FAILED | Node initialization failed |
| 1004 | NODE_ALREADY_EXISTS | A node with this name already exists |
| 1005 | NODE_NOT_FOUND | Specified node was not found |
| 1006 | NODE_NAME_EMPTY | Node name is empty |
| 1007 | NODE_NAME_RESERVED | Node name uses reserved prefix |

#### Topic Errors (2000-2999)

| Code | Name | Description |
|------|------|-------------|
| 2001 | TOPIC_NAME_INVALID | Topic name is invalid |
| 2002 | TOPIC_NOT_AVAILABLE | Topic is not available |
| 2003 | PUBLISHER_CREATION_FAILED | Failed to create publisher |
| 2004 | SUBSCRIBER_CREATION_FAILED | Failed to create subscriber |
| 2005 | TOPIC_ALREADY_EXISTS | Topic already registered |
| 2006 | TOPIC_TYPE_MISMATCH | Message type doesn't match |
| 2007 | TOPIC_NAME_EMPTY | Topic name is empty |

#### Service Errors (3000-3999)

| Code | Name | Description |
|------|------|-------------|
| 3001 | SERVICE_NAME_INVALID | Service name is invalid |
| 3002 | SERVICE_NOT_AVAILABLE | Service is not available |
| 3003 | SERVICE_CREATION_FAILED | Failed to create service |
| 3004 | CLIENT_CREATION_FAILED | Failed to create service client |
| 3005 | SERVICE_CALL_FAILED | Service call failed |
| 3006 | SERVICE_TIMEOUT | Service call timed out |
| 3007 | SERVICE_TYPE_MISMATCH | Service type doesn't match |

#### Parameter Errors (4000-4999)

| Code | Name | Description |
|------|------|-------------|
| 4001 | PARAMETER_NOT_DECLARED | Parameter was not declared |
| 4002 | PARAMETER_TYPE_MISMATCH | Parameter type doesn't match |
| 4003 | PARAMETER_READ_ONLY | Parameter is read-only |
| 4004 | PARAMETER_INVALID_VALUE | Parameter value is invalid |
| 4005 | PARAMETER_ALREADY_DECLARED | Parameter already declared |
| 4006 | PARAMETER_NAME_INVALID | Parameter name is invalid |
| 4007 | PARAMETER_RANGE_VIOLATION | Parameter value out of range |

#### QoS Errors (5000-5999)

| Code | Name | Description |
|------|------|-------------|
| 5001 | QOS_INCOMPATIBLE | QoS settings are incompatible |
| 5002 | QOS_RELIABILITY_MISMATCH | Reliability settings don't match |
| 5003 | QOS_DURABILITY_MISMATCH | Durability settings don't match |
| 5004 | QOS_DEADLINE_MISSED | QoS deadline was missed |
| 5005 | QOS_LIVELINESS_LOST | Liveliness assertion failed |
| 5006 | QOS_INVALID_PROFILE | Invalid QoS profile specified |

#### Executor Errors (6000-6999)

| Code | Name | Description |
|------|------|-------------|
| 6001 | EXECUTOR_NODE_ALREADY_ADDED | Node already added to an executor |
| 6002 | EXECUTOR_CALLBACK_ERROR | Callback execution error |
| 6003 | EXECUTOR_SPIN_ERROR | Error during spin operation |
| 6004 | EXECUTOR_INVALID_STATE | Executor in invalid state |
| 6005 | CALLBACK_GROUP_ERROR | Callback group configuration error |

#### Timer Errors (7000-7999)

| Code | Name | Description |
|------|------|-------------|
| 7001 | TIMER_CREATION_FAILED | Failed to create timer |
| 7002 | TIMER_CANCELLED | Timer was cancelled |
| 7003 | TIMER_INVALID_PERIOD | Invalid timer period specified |

#### Action Errors (8000-8999)

| Code | Name | Description |
|------|------|-------------|
| 8001 | ACTION_SERVER_ERROR | Action server error |
| 8002 | ACTION_CLIENT_ERROR | Action client error |
| 8003 | ACTION_GOAL_REJECTED | Action goal was rejected |
| 8004 | ACTION_CANCELLED | Action was cancelled |

#### Internal Errors (9000-9999)

| Code | Name | Description |
|------|------|-------------|
| 9001 | RCL_ERROR | Error from rcl layer |
| 9002 | RMW_ERROR | Error from rmw layer |
| 9003 | ALLOCATION_FAILED | Memory allocation failed |
| 9004 | INTERNAL_ERROR | Internal error |

## Exception Hierarchy

```
std::exception
└── rclcpp::exceptions::RclcppException
    ├── rclcpp::exceptions::NodeException
    │   ├── rclcpp::exceptions::InvalidNodeNameError
    │   ├── rclcpp::exceptions::InvalidNamespaceError
    │   └── rclcpp::exceptions::NodeInitializationError
    ├── rclcpp::exceptions::TopicException
    │   ├── rclcpp::exceptions::InvalidTopicNameError
    │   └── rclcpp::exceptions::TopicNotAvailableError
    ├── rclcpp::exceptions::ServiceException
    │   ├── rclcpp::exceptions::InvalidServiceNameError
    │   └── rclcpp::exceptions::ServiceNotAvailableError
    ├── rclcpp::exceptions::ParameterException
    │   ├── rclcpp::exceptions::ParameterNotDeclaredException
    │   ├── rclcpp::exceptions::ParameterTypeMismatchException
    │   └── rclcpp::exceptions::InvalidParameterValueException
    ├── rclcpp::exceptions::QoSException
    │   └── rclcpp::exceptions::QoSIncompatibleError
    └── rclcpp::exceptions::ExecutorException
        └── rclcpp::exceptions::CallbackGroupError
```

## Suggestion Format

### Structure

Each error can have associated suggestions in a structured format:

```cpp
struct ErrorSuggestion {
  std::string primary;        // Main suggestion
  std::vector<std::string> alternatives;  // Alternative solutions
  std::string documentation_url;  // Link to docs (optional)
};
```

### Suggestion Templates

#### For Node Name Errors
```
Primary: "Node names must start with a letter or underscore, contain only alphanumeric characters and underscores"
Alternatives:
  - "Check for invalid characters: {invalid_chars}"
  - "Consider using: {suggested_name}"
Documentation: "https://docs.ros.org/en/rolling/Concepts/About-ROS-2-Names.html"
```

#### For Parameter Errors
```
Primary: "Parameter '{param_name}' must be declared before use"
Alternatives:
  - "Call declare_parameter<{type}>('{param_name}', default_value) first"
  - "Available parameters: {available_params}"
Documentation: "https://docs.ros.org/en/rolling/Tutorials/Parameters.html"
```

#### For QoS Errors
```
Primary: "Publisher and subscriber QoS settings are incompatible"
Alternatives:
  - "Publisher: {pub_qos}, Subscriber: {sub_qos}"
  - "Consider using compatible QoS profiles"
Documentation: "https://docs.ros.org/en/rolling/Concepts/About-Quality-of-Service-Settings.html"
```

## Message Format

### Standard Format

```
[ERROR_CODE] Error Type: Brief Description

Context:
  - Key: Value
  - Key: Value

Details:
  Detailed explanation of what went wrong.

Suggestion:
  How to fix this issue.

  Alternatives:
    - Alternative solution 1
    - Alternative solution 2

Location: file.cpp:123 in function_name()
```

### Compact Format (for what())

```
[ERROR_CODE] Brief description. Suggestion: How to fix. (file.cpp:123)
```

## Context Builder API

```cpp
class ErrorContext {
public:
  ErrorContext& with_node_name(const std::string& name);
  ErrorContext& with_topic_name(const std::string& name);
  ErrorContext& with_service_name(const std::string& name);
  ErrorContext& with_parameter_name(const std::string& name);
  ErrorContext& with_expected_type(const std::string& type);
  ErrorContext& with_actual_type(const std::string& type);
  ErrorContext& with_qos_profile(const std::string& profile);
  ErrorContext& with_custom(const std::string& key, const std::string& value);

  std::string format() const;
  std::map<std::string, std::string> as_map() const;
};
```

## Thread Safety Considerations

1. **Immutable Exception Data**: Once constructed, exception data is immutable
2. **Thread-local Formatting**: Format buffers are thread-local
3. **Copy-on-Write**: Large strings use copy-on-write semantics
4. **Atomic Reference Counting**: Shared data uses atomic reference counting

## Performance Considerations

1. **Lazy Formatting**: Full message formatted only when what() called
2. **Small String Optimization**: Short messages avoid heap allocation
3. **Move Semantics**: Support for move construction and assignment
4. **Constexpr Error Codes**: Error codes computed at compile time

## Backward Compatibility

### Preserved Behavior
- Existing exception types continue to work
- what() returns a useful message
- Can be caught as std::exception

### New Capabilities (Opt-in)
- Error codes via error_code() method
- Suggestions via suggestion() method
- Context via context() method
- Stack trace via stack_trace() method (if enabled)

### Migration Path

Old code:
```cpp
try {
  // ...
} catch (const std::exception& e) {
  RCLCPP_ERROR(logger, "Error: %s", e.what());
}
```

Enhanced code:
```cpp
try {
  // ...
} catch (const rclcpp::exceptions::RclcppException& e) {
  RCLCPP_ERROR(logger, "[%d] %s", e.error_code(), e.what());
  RCLCPP_INFO(logger, "Suggestion: %s", e.suggestion().c_str());
} catch (const std::exception& e) {
  RCLCPP_ERROR(logger, "Error: %s", e.what());
}
```

# Enhanced Error Handling in rclcpp

This document describes the enhanced error handling system for rclcpp, which provides more actionable and user-friendly error messages.

## Overview

The enhanced error handling system introduces:

- **Error Codes**: Unique numeric identifiers for each error type
- **Contextual Information**: Details about what was being attempted when the error occurred
- **Recovery Suggestions**: Actionable advice on how to fix the error
- **Source Location**: File and line information for debugging
- **Exception Hierarchy**: Specialized exception classes for different error categories

## Basic Usage

### Throwing Exceptions

```cpp
#include "rclcpp/exceptions/error_macros.hpp"

// Simple throw with error code and message
RCLCPP_THROW(ErrorCode::NODE_NAME_INVALID, "Node name cannot start with a number");

// Throw with a suggestion
RCLCPP_THROW_WITH_SUGGESTION(
  ErrorCode::PARAMETER_NOT_DECLARED,
  "Parameter 'max_speed' was not found",
  "Declare the parameter first with declare_parameter()");

// Using specialized exceptions
RCLCPP_THROW_INVALID_NODE_NAME("123_bad_name", "starts with a number");
RCLCPP_THROW_PARAMETER_NOT_DECLARED("my_param");
```

### Catching Exceptions

```cpp
try {
  // Code that might throw
  auto node = rclcpp::Node::make_shared("123_invalid");
} catch (const rclcpp::exceptions::InvalidNodeNameError& e) {
  // Handle specific node name error
  RCLCPP_ERROR(logger, "Invalid node name: %s", e.what());
  RCLCPP_INFO(logger, "Suggestion: %s", e.suggestion().c_str());
} catch (const rclcpp::exceptions::NodeException& e) {
  // Handle any node-related error
  RCLCPP_ERROR(logger, "Node error [%d]: %s",
    static_cast<int>(e.error_code()), e.what());
} catch (const rclcpp::exceptions::RclcppException& e) {
  // Handle any rclcpp exception
  RCLCPP_ERROR(logger, "Error: %s", e.what());
  RCLCPP_ERROR(logger, "Detailed report:\n%s", e.detailed_report().c_str());
} catch (const std::exception& e) {
  // Backward compatible - still works as std::exception
  RCLCPP_ERROR(logger, "Exception: %s", e.what());
}
```

## Exception Classes

### Base Class: RclcppException

All enhanced exceptions inherit from `RclcppException`, which provides:

```cpp
class RclcppException : public std::exception {
public:
  // Error identification
  ErrorCode error_code() const noexcept;
  ErrorCategory error_category() const noexcept;
  ErrorSeverity error_severity() const noexcept;

  // Error details
  const std::string& message() const noexcept;
  const std::string& suggestion() const noexcept;
  const ErrorSuggestion& full_suggestion() const noexcept;

  // Context
  std::string context() const;
  const std::map<std::string, std::string>& context_map() const noexcept;

  // Source location
  const char* file_name() const noexcept;
  const char* function_name() const noexcept;
  uint32_t line() const noexcept;
  std::string location_string() const;

  // Standard interface
  const char* what() const noexcept override;

  // Detailed output
  std::string detailed_report() const;
};
```

### Specialized Exceptions

#### Node Exceptions
- `InvalidNodeNameError` - Invalid node name
- `InvalidNamespaceError` - Invalid namespace
- `NodeInitializationError` - Node init failure

#### Topic Exceptions
- `InvalidTopicNameError` - Invalid topic name

#### Service Exceptions
- `InvalidServiceNameError` - Invalid service name
- `ServiceNotAvailableError` - Service not found

#### Parameter Exceptions
- `ParameterNotDeclaredException` - Undeclared parameter
- `ParameterTypeMismatchException` - Type mismatch
- `InvalidParameterValueException` - Invalid value

#### QoS Exceptions
- `QoSIncompatibleError` - QoS incompatibility

#### Executor Exceptions
- `CallbackGroupError` - Callback group issues

## Adding Context

Use the `ErrorContext` class to add relevant information:

```cpp
auto context = rclcpp::exceptions::make_context()
  .with_node_name("my_node")
  .with_topic_name("/sensor_data")
  .with("custom_key", "custom_value");

throw RclcppException(
  ErrorCode::TOPIC_NAME_INVALID,
  "Topic name validation failed",
  ErrorSuggestion("Check topic naming rules"),
  context);
```

## Conditional Throwing

```cpp
// Throw if condition is true
RCLCPP_THROW_IF(name.empty(), ErrorCode::NODE_NAME_EMPTY, "Name cannot be empty");

// Throw if condition is false
RCLCPP_THROW_UNLESS(is_valid(name), ErrorCode::NODE_NAME_INVALID, "Name is invalid");

// Throw if pointer is null
RCLCPP_THROW_IF_NULL(ptr, ErrorCode::INTERNAL_ERROR, "Pointer must not be null");
```

## Formatted Messages

```cpp
// Build formatted error message
std::string msg = RCLCPP_ERROR_MSG("Parameter " << name << " has value " << value);

// Throw with formatted message
RCLCPP_THROW_FMT(ErrorCode::PARAMETER_INVALID_VALUE,
  "Value " << value << " is outside range [" << min << ", " << max << "]");
```

## Error Codes

Error codes follow a structured format:

| Range | Category | Description |
|-------|----------|-------------|
| 1000-1999 | NODE | Node-related errors |
| 2000-2999 | TOPIC | Topic and pub/sub errors |
| 3000-3999 | SERVICE | Service-related errors |
| 4000-4999 | PARAMETER | Parameter handling errors |
| 5000-5999 | QOS | Quality of Service errors |
| 6000-6999 | EXECUTOR | Executor and callback errors |
| 7000-7999 | TIMER | Timer-related errors |
| 8000-8999 | ACTION | Action-related errors |
| 9000-9999 | INTERNAL | Internal/system errors |

See [Error Codes Reference](error-codes-reference.md) for the complete list.

## Best Practices

### 1. Use Specific Exceptions

```cpp
// Good - specific exception
throw InvalidNodeNameError(name, "starts with a number");

// Less specific - use only when needed
throw RclcppException(ErrorCode::NODE_NAME_INVALID, "Invalid name");
```

### 2. Always Include Suggestions

```cpp
// Good - includes actionable suggestion
RCLCPP_THROW_WITH_SUGGESTION(
  ErrorCode::PARAMETER_NOT_DECLARED,
  "Parameter not found",
  "Call declare_parameter() before get_parameter()");
```

### 3. Add Relevant Context

```cpp
// Good - includes helpful context
auto ctx = context_for_parameter(param_name)
  .with_expected_type("double")
  .with_actual_type("string");

throw ParameterTypeMismatchException(param_name, "double", "string");
```

### 4. Catch Specific First

```cpp
try {
  // ...
} catch (const InvalidNodeNameError& e) {
  // Handle specific case
} catch (const NodeException& e) {
  // Handle category
} catch (const RclcppException& e) {
  // Handle any rclcpp error
} catch (const std::exception& e) {
  // Handle other errors
}
```

## Backward Compatibility

The enhanced exception system is fully backward compatible:

- All exceptions inherit from `std::exception`
- `what()` returns a useful message
- Existing `catch (const std::exception&)` blocks continue to work
- No changes required to existing error handling code

## Migration Guide

To migrate from the old exception system:

1. **No changes required**: Existing code continues to work
2. **Gradual adoption**: Replace `throw std::runtime_error(...)` with enhanced exceptions
3. **Enhanced catching**: Optionally update catch blocks to access new features

```cpp
// Old code (still works)
try {
  // ...
} catch (const std::exception& e) {
  std::cerr << e.what() << std::endl;
}

// Enhanced code (optional upgrade)
try {
  // ...
} catch (const rclcpp::exceptions::RclcppException& e) {
  std::cerr << "Error [" << static_cast<int>(e.error_code()) << "]: "
            << e.message() << std::endl;
  std::cerr << "Suggestion: " << e.suggestion() << std::endl;
  std::cerr << "Location: " << e.location_string() << std::endl;
} catch (const std::exception& e) {
  std::cerr << e.what() << std::endl;
}
```

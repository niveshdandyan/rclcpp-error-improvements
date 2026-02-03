# Enhanced Error Messages for rclcpp

## Summary

This PR introduces an enhanced error handling system for rclcpp that provides more actionable and user-friendly error messages. The new system includes:

- Structured error codes for programmatic handling
- Contextual information about errors
- Recovery suggestions to help users fix issues quickly
- Source location tracking for easier debugging
- A hierarchical exception system organized by error category

## Motivation

Current rclcpp error messages often lack the context and guidance needed for users to quickly resolve issues. Common pain points include:

- Cryptic messages like "rcl_node_init() failed" without explanation
- No suggestions for how to fix common mistakes
- Missing context about what operation was being attempted
- No error codes for programmatic error handling
- Difficulty distinguishing between error types programmatically

## Changes

### New Files

- `include/rclcpp/exceptions/error_codes.hpp` - Error code definitions and utilities
- `include/rclcpp/exceptions/enhanced_exceptions.hpp` - Exception class hierarchy
- `include/rclcpp/exceptions/error_macros.hpp` - Convenience macros for throwing
- `src/exceptions/enhanced_exceptions.cpp` - Implementation
- `test/test_enhanced_exceptions.cpp` - Comprehensive test suite
- `docs/error-handling.md` - User documentation
- `docs/error-codes-reference.md` - Complete error code reference

### Exception Hierarchy

```
std::exception
└── RclcppException
    ├── NodeException
    │   ├── InvalidNodeNameError
    │   ├── InvalidNamespaceError
    │   └── NodeInitializationError
    ├── TopicException
    │   └── InvalidTopicNameError
    ├── ServiceException
    │   ├── InvalidServiceNameError
    │   └── ServiceNotAvailableError
    ├── ParameterException
    │   ├── ParameterNotDeclaredException
    │   ├── ParameterTypeMismatchException
    │   └── InvalidParameterValueException
    ├── QoSException
    │   └── QoSIncompatibleError
    └── ExecutorException
        └── CallbackGroupError
```

### Error Code Categories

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

### Key Features

#### 1. Error Codes
```cpp
// Programmatic error handling
catch (const RclcppException& e) {
  if (e.error_code() == ErrorCode::PARAMETER_NOT_DECLARED) {
    // Handle specifically
  }
}
```

#### 2. Recovery Suggestions
```cpp
// Exceptions include actionable suggestions
ParameterNotDeclaredException ex("speed");
// what() returns:
// "[4001] Parameter 'speed' has not been declared (parameter_name=speed)
//  | Suggestion: Declare the parameter before use with declare_parameter<T>(name, default_value)"
```

#### 3. Context Information
```cpp
// Rich context for debugging
auto context = make_context()
  .with_node_name("robot_controller")
  .with_parameter_name("max_velocity");
```

#### 4. Source Location
```cpp
// Automatic capture of throw location
// Output includes: [/path/to/file.cpp:123]
```

#### 5. Convenience Macros
```cpp
RCLCPP_THROW_IF(value < 0, ErrorCode::PARAMETER_INVALID_VALUE, "Value must be positive");
RCLCPP_THROW_PARAMETER_NOT_DECLARED("my_param");
RCLCPP_THROW_FMT(ErrorCode::NODE_NAME_INVALID, "Name '" << name << "' is invalid");
```

## Example Usage

### Before (Old Style)
```cpp
try {
  // ... code that throws
} catch (const std::exception& e) {
  RCLCPP_ERROR(logger, "Error: %s", e.what());
  // Output: "Error: rcl_node_init() failed"
  // User has no idea how to fix this
}
```

### After (Enhanced)
```cpp
try {
  // ... code that throws
} catch (const rclcpp::exceptions::RclcppException& e) {
  RCLCPP_ERROR(logger, "Error [%d]: %s",
    static_cast<int>(e.error_code()), e.what());
  RCLCPP_INFO(logger, "Suggestion: %s", e.suggestion().c_str());
  // Output:
  // "Error [1001]: Invalid node name '123_robot' (node_name=123_robot)"
  // "Suggestion: Node names must start with a letter or underscore..."
}
```

## Backward Compatibility

This implementation is fully backward compatible:

- All new exceptions inherit from `std::exception`
- `what()` returns a comprehensive message
- Existing `catch (const std::exception&)` blocks continue to work
- No changes required to existing user code
- New features are opt-in through the enhanced API

## Testing

The PR includes comprehensive tests covering:

- Error code categorization and utilities
- ErrorSuggestion construction and formatting
- ErrorContext building and chaining
- RclcppException construction, copying, and moving
- All specialized exception classes
- Macro functionality
- Thread safety of exception operations
- Backward compatibility with std::exception

## Performance Considerations

- Lazy formatting: `what()` message formatted only when first called
- Small string optimization used where applicable
- Move semantics fully supported
- Thread-safe formatting with minimal locking
- No overhead when enhanced features are not used

## Documentation

- User guide: `docs/error-handling.md`
- Error code reference: `docs/error-codes-reference.md`
- Inline documentation in all header files

## Checklist

- [x] Error codes defined for all common error types
- [x] Exception hierarchy covers all major categories
- [x] Recovery suggestions included for all exceptions
- [x] Source location captured automatically
- [x] Backward compatible with std::exception
- [x] Thread-safe implementation
- [x] Comprehensive test coverage
- [x] Documentation complete
- [x] Follows ROS 2 coding standards
- [x] Uses [[nodiscard]] and noexcept appropriately

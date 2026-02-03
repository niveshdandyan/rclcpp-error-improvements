# Error Pattern Analysis for rclcpp

## Executive Summary

This document analyzes the current state of error handling in rclcpp, identifies pain points, and catalogs cryptic error messages that need improvement.

## Current Exception Hierarchy

### Existing Exception Classes in rclcpp

1. **rclcpp::exceptions::InvalidNodeNameError**
   - Thrown when node name validation fails
   - Current message: Often just returns RCL error string without context

2. **rclcpp::exceptions::InvalidNamespaceError**
   - Thrown for invalid namespace strings
   - Pain point: Doesn't specify what makes a namespace valid

3. **rclcpp::exceptions::InvalidTopicNameError**
   - Thrown when topic name is invalid
   - Current: Returns raw rcl validation error

4. **rclcpp::exceptions::InvalidServiceNameError**
   - Similar issues to topic name error

5. **rclcpp::exceptions::ParameterNotDeclaredException**
   - Thrown when accessing undeclared parameter
   - Missing: Which parameters are available

6. **rclcpp::exceptions::InvalidParameterValueException**
   - Thrown for invalid parameter values
   - Missing: What values are acceptable

7. **rclcpp::exceptions::InvalidQosOverridesException**
   - QoS override validation failures
   - Missing: What QoS settings are valid

## Identified Pain Points

### 1. Lack of Actionable Information
- Error messages describe WHAT went wrong but not HOW to fix it
- No suggestions for common mistakes
- No links to documentation

### 2. Missing Context
- Stack traces not available
- No information about the node/component that threw
- No error codes for programmatic handling

### 3. Cryptic Messages from rcl Layer
- Many exceptions just wrap rcl error strings
- These strings are often technical and not user-friendly
- Example: "rcl_node_init() failed: RCL_RET_NODE_INVALID_NAME"

### 4. Inconsistent Error Handling
- Some errors throw exceptions
- Some use return codes
- Some log and continue
- No unified error handling strategy

### 5. No Error Categorization
- Cannot programmatically determine error type
- Hard to implement error recovery strategies
- No error codes for internationalization

## Catalog of Cryptic Error Messages

### Node Creation Errors

| Current Message | Problem | Suggested Improvement |
|----------------|---------|----------------------|
| "node name is invalid" | No explanation of rules | Include naming rules and what specifically violated them |
| "namespace is invalid" | Same issue | Explain namespace format requirements |
| "rcl_node_init() failed" | Too technical | Translate to user-friendly message with suggestion |

### Topic/Service Errors

| Current Message | Problem | Suggested Improvement |
|----------------|---------|----------------------|
| "topic name is invalid" | No specifics | Show what character(s) are invalid |
| "service not available" | No help | Suggest checking if server is running, list available services |
| "publisher already registered" | No resolution | Explain how to check for duplicates |

### Parameter Errors

| Current Message | Problem | Suggested Improvement |
|----------------|---------|----------------------|
| "parameter not declared" | No alternatives | List available parameters, suggest declare_parameter() |
| "parameter wrong type" | Missing expected type | Show expected vs actual type |
| "parameter read-only" | No workaround | Explain when parameter can be set |

### QoS Errors

| Current Message | Problem | Suggested Improvement |
|----------------|---------|----------------------|
| "QoS incompatible" | No details | Show both QoS settings and what's incompatible |
| "deadline missed" | No context | Include topic name, expected vs actual timing |

### Executor Errors

| Current Message | Problem | Suggested Improvement |
|----------------|---------|----------------------|
| "node already added" | No resolution | Show which executor has it |
| "callback group error" | Vague | Explain callback group types and requirements |

## Common User Mistakes

### 1. Node Naming
- Starting with number
- Using invalid characters
- Using reserved names (starting with '_')

### 2. Parameter Usage
- Using get_parameter() without declare_parameter()
- Wrong type in get_parameter<T>()
- Not handling undeclared parameters

### 3. Topic/Service Names
- Missing leading slash
- Invalid characters in name
- Namespace confusion

### 4. QoS Configuration
- Incompatible durability settings
- Mismatched reliability settings
- History depth issues

### 5. Executor Usage
- Adding node to multiple executors
- Callback group configuration errors
- Spinning from callback

## Recommendations for Enhancement

### 1. Error Code System
- Unique numeric codes for each error type
- Hierarchical categorization (1xxx = node errors, 2xxx = topic errors, etc.)
- Stable codes for programmatic handling

### 2. Contextual Information
- Include relevant names (node name, topic name, etc.)
- Add source location (file, line, function)
- Optional stack trace for debugging

### 3. Recovery Suggestions
- Add "Did you mean...?" suggestions
- Include common fixes
- Link to documentation

### 4. Enhanced Exception Hierarchy
```
RclcppException (base)
├── NodeException
│   ├── InvalidNodeNameError
│   └── NodeInitializationError
├── TopicException
│   ├── InvalidTopicNameError
│   └── TopicNotAvailableError
├── ServiceException
│   ├── InvalidServiceNameError
│   └── ServiceNotAvailableError
├── ParameterException
│   ├── ParameterNotDeclaredException
│   └── ParameterTypeMismatchError
└── QoSException
    └── QoSIncompatibleError
```

### 5. Backward Compatibility
- New exceptions inherit from std::exception
- Existing exception types preserved as aliases
- what() returns comprehensive but readable message

## Priority Areas for Improvement

1. **High Priority**
   - Node creation errors (most common entry point)
   - Parameter handling errors (frequent pain point)
   - Topic/service name validation

2. **Medium Priority**
   - QoS compatibility errors
   - Executor errors
   - Callback group errors

3. **Lower Priority**
   - Timer errors
   - Guard condition errors
   - Wait set errors

## Conclusion

The current error handling in rclcpp provides basic information but lacks the contextual detail and actionable suggestions that would help users quickly resolve issues. The proposed enhancements will:

1. Reduce debugging time
2. Improve user experience
3. Enable programmatic error handling
4. Maintain backward compatibility

The following design phase will specify the exact implementation details.

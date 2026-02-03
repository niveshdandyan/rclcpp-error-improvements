# Commit Message

```
feat(exceptions): add enhanced error messages with codes and suggestions

Introduce a comprehensive enhanced error handling system for rclcpp
that provides more actionable and user-friendly error messages.

Key features:
- Error codes for programmatic error handling (1000-9999 by category)
- Contextual information attached to exceptions
- Recovery suggestions to help users resolve issues quickly
- Source location tracking (file, line, function)
- Hierarchical exception classes organized by category

Exception hierarchy:
- RclcppException (base class)
  - NodeException, TopicException, ServiceException
  - ParameterException, QoSException, ExecutorException

New files:
- error_codes.hpp: ErrorCode enum and utility functions
- enhanced_exceptions.hpp: Exception class definitions
- error_macros.hpp: RCLCPP_THROW_* convenience macros
- enhanced_exceptions.cpp: Implementation
- test_enhanced_exceptions.cpp: GTest test suite

This change is fully backward compatible - all new exceptions inherit
from std::exception and existing error handling code continues to work.

Signed-off-by: niveshdandyan <niveshdandyan@users.noreply.github.com>
```

## Alternative Short Form

```
feat(exceptions): add enhanced error messages with codes and suggestions

Add RclcppException base class with error codes, contextual information,
and recovery suggestions. Includes specialized exceptions for nodes,
topics, services, parameters, QoS, and executors. Fully backward
compatible with existing std::exception handling.

Signed-off-by: niveshdandyan <niveshdandyan@users.noreply.github.com>
```

## Conventional Commit Format

- **Type**: `feat` (new feature)
- **Scope**: `exceptions`
- **Subject**: add enhanced error messages with codes and suggestions
- **Body**: Detailed description of changes
- **Footer**: DCO sign-off

## Breaking Changes

None. This is a backward-compatible addition.

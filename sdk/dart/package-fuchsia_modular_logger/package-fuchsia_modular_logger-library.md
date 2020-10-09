
# logger library



## Classes

##### [Level](../package-logging_logging/Level-class.md)

<a href="../package-logging_logging/Level-class.md">Level</a>s to control logging output. Logging can be enabled to include all
levels above certain <a href="../package-logging_logging/Level-class.md">Level</a>. <a href="../package-logging_logging/Level-class.md">Level</a>s are ordered using an integer
value <a href="../package-logging_logging/Level/value.md">Level.value</a>. The predefined <a href="../package-logging_logging/Level-class.md">Level</a> constants below are sorted as
follows (in descending order): <a href="../package-logging_logging/Level/SHOUT-constant.md">Level.SHOUT</a>, <a href="../package-logging_logging/Level/SEVERE-constant.md">Level.SEVERE</a>,
<a href="../package-logging_logging/Level/WARNING-constant.md">Level.WARNING</a>, <a href="../package-logging_logging/Level/INFO-constant.md">Level.INFO</a>, <a href="../package-logging_logging/Level/CONFIG-constant.md">Level.CONFIG</a>, <a href="../package-logging_logging/Level/FINE-constant.md">Level.FINE</a>, <a href="../package-logging_logging/Level/FINER-constant.md">Level.FINER</a>,
<a href="../package-logging_logging/Level/FINEST-constant.md">Level.FINEST</a>, and <a href="../package-logging_logging/Level/ALL-constant.md">Level.ALL</a>. [...](../package-logging_logging/Level-class.md)

##### [Logger](../package-logging_logging/Logger-class.md)

Use a <a href="../package-logging_logging/Logger-class.md">Logger</a> to log debug messages. [...](../package-logging_logging/Logger-class.md)

##### [LogRecord](../package-logging_logging/LogRecord-class.md)

A log entry representation used to propagate information from <a href="../package-logging_logging/Logger-class.md">Logger</a> to
individual handlers. 




## Constants

##### [defaultLevel](../package-logging_logging/defaultLevel-constant.md) const [Level](../package-logging_logging/Level-class.md)

The default <a href="../package-logging_logging/Level-class.md">Level</a>.   



## Properties

##### [hierarchicalLoggingEnabled](../package-logging_logging/hierarchicalLoggingEnabled.md) &#8596; [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Whether to allow fine-grain logging and configuration of loggers in a
hierarchy. [...](../package-logging_logging/hierarchicalLoggingEnabled.md)  
_read / write_

##### [log](../package-fuchsia_logger_logger/log.md) &#8596; [Logger](../package-logging_logging/Logger-class.md)

The logger instance in which logs will be written. [...](../package-fuchsia_logger_logger/log.md)  
_read / write_

##### [recordStackTraceAtLevel](../package-logging_logging/recordStackTraceAtLevel.md) &#8596; [Level](../package-logging_logging/Level-class.md)

Automatically record stack traces for any message of this level or above. [...](../package-logging_logging/recordStackTraceAtLevel.md)  
_read / write_


## Functions

##### [setupLogger](../package-fuchsia_logger_logger/setupLogger.md)({[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, [Level](../package-logging_logging/Level-class.md) level, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)> globalTags, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) forceShowCodeLocation}) void

Sets up the default logger for the current Dart application. [...](../package-fuchsia_logger_logger/setupLogger.md)  




## Typedefs

##### [~~LoggerHandler~~](../package-logging_logging/LoggerHandler.md)([LogRecord](../package-logging_logging/LogRecord-class.md) record) void

Handler callback to process log entries as they are added to a <a href="../package-logging_logging/Logger-class.md">Logger</a>.   
_@[Deprecated](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Deprecated-class.html)(&#39;Will be removed in 1.0.0&#39;)_




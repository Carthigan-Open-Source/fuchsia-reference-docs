
# logger library

    *<Null safety>*


## Classes

##### [Level](../package-fuchsia_logger_logger/Level-class.md)

<a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>s to control logging output. Logging can be enabled to include all
levels above certain <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>. <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>s are ordered using an integer
value <a href="../package-fuchsia_logger_logger/Level/value.md">Level.value</a>. The predefined <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a> constants below are sorted as
follows (in descending order): <a href="../package-fuchsia_logger_logger/Level/SHOUT-constant.md">Level.SHOUT</a>, <a href="../package-fuchsia_logger_logger/Level/SEVERE-constant.md">Level.SEVERE</a>,
<a href="../package-fuchsia_logger_logger/Level/WARNING-constant.md">Level.WARNING</a>, <a href="../package-fuchsia_logger_logger/Level/INFO-constant.md">Level.INFO</a>, <a href="../package-fuchsia_logger_logger/Level/CONFIG-constant.md">Level.CONFIG</a>, <a href="../package-fuchsia_logger_logger/Level/FINE-constant.md">Level.FINE</a>, <a href="../package-fuchsia_logger_logger/Level/FINER-constant.md">Level.FINER</a>,
<a href="../package-fuchsia_logger_logger/Level/FINEST-constant.md">Level.FINEST</a>, and <a href="../package-fuchsia_logger_logger/Level/ALL-constant.md">Level.ALL</a>. [...](../package-fuchsia_logger_logger/Level-class.md)

##### [Logger](../package-fuchsia_logger_logger/Logger-class.md)

Use a <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a> to log debug messages. [...](../package-fuchsia_logger_logger/Logger-class.md)

##### [LogRecord](../package-fuchsia_logger_logger/LogRecord-class.md)

A log entry representation used to propagate information from <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a> to
individual handlers. 




## Constants

##### [defaultLevel](../package-fuchsia_logger_logger/defaultLevel-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

The default <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>.   



## Properties

##### [hierarchicalLoggingEnabled](../package-fuchsia_logger_logger/hierarchicalLoggingEnabled.md) &#8596; bool

Whether to allow fine-grain logging and configuration of loggers in a
hierarchy. [...](../package-fuchsia_logger_logger/hierarchicalLoggingEnabled.md)  
_read / write_

##### [log](../package-fuchsia_logger_logger/log.md) &#8596; [Logger](../package-fuchsia_logger_logger/Logger-class.md)

The logger instance in which logs will be written. [...](../package-fuchsia_logger_logger/log.md)  
_read / write_

##### [recordStackTraceAtLevel](../package-fuchsia_logger_logger/recordStackTraceAtLevel.md) &#8596; [Level](../package-fuchsia_logger_logger/Level-class.md)

Automatically record stack traces for any message of this level or above. [...](../package-fuchsia_logger_logger/recordStackTraceAtLevel.md)  
_read / write_


## Functions

##### [setupLogger](../package-fuchsia_logger_logger/setupLogger.md)({String? name, [Level](../package-fuchsia_logger_logger/Level-class.md)? level, List&lt;String>? globalTags, bool? forceShowCodeLocation}) void

Sets up the default logger for the current Dart application. [...](../package-fuchsia_logger_logger/setupLogger.md)  




## Typedefs

##### [~~LoggerHandler~~](../package-fuchsia_logger_logger/LoggerHandler.md)([LogRecord](../package-fuchsia_logger_logger/LogRecord-class.md) record) void

Handler callback to process log entries as they are added to a <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a>.   
_@Deprecated(&#39;Will be removed in 1.0.0&#39;)_





# LogRecord class

    *<Null safety>*

<p>A log entry representation used to propagate information from <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a> to
individual handlers.</p>


## Constructors

[LogRecord](../package-fuchsia_logger_logger/LogRecord/LogRecord.md) ([Level](../package-fuchsia_logger_logger/Level-class.md) level, String message, String loggerName, [Object error, StackTrace stackTrace, Zone zone, Object object])

   
 


## Properties

##### [error](../package-fuchsia_logger_logger/LogRecord/error.md) &#8594; Object

Associated error (if any) when recording errors messages.   
_final_

##### [hashCode](../package-fuchsia_logger_logger/LogRecord/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_logger_logger/LogRecord/hashCode.md)  
_read-only, inherited_

##### [level](../package-fuchsia_logger_logger/LogRecord/level.md) &#8594; [Level](../package-fuchsia_logger_logger/Level-class.md)

   
_final_

##### [loggerName](../package-fuchsia_logger_logger/LogRecord/loggerName.md) &#8594; String

Logger where this record is stored.   
_final_

##### [message](../package-fuchsia_logger_logger/LogRecord/message.md) &#8594; String

   
_final_

##### [object](../package-fuchsia_logger_logger/LogRecord/object.md) &#8594; Object

Non-string message passed to Logger.   
_final_

##### [runtimeType](../package-fuchsia_logger_logger/LogRecord/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [sequenceNumber](../package-fuchsia_logger_logger/LogRecord/sequenceNumber.md) &#8594; int

Unique sequence number greater than all log records created before it.   
_final_

##### [stackTrace](../package-fuchsia_logger_logger/LogRecord/stackTrace.md) &#8594; StackTrace

Associated stackTrace (if any) when recording errors messages.   
_final_

##### [time](../package-fuchsia_logger_logger/LogRecord/time.md) &#8594; DateTime

Time when this record was created.   
_final_

##### [zone](../package-fuchsia_logger_logger/LogRecord/zone.md) &#8594; Zone

Zone of the calling code which resulted in this LogRecord.   
_final_


## Methods

##### [noSuchMethod](../package-fuchsia_logger_logger/LogRecord/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_logger_logger/LogRecord/noSuchMethod.md)  
_inherited_

##### [toString](../package-fuchsia_logger_logger/LogRecord/toString.md)() String

Returns a string representation of this object.   
_override_


## Operators

##### [operator ==](../package-fuchsia_logger_logger/LogRecord/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_logger_logger/LogRecord/operator_equals.md)  
_inherited_






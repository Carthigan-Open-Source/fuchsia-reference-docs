
# LogRecord class

    *<Null safety>*

<p>A log entry representation used to propagate information from <a href="../package-logging_logging/Logger-class.md">Logger</a> to
individual handlers.</p>


## Constructors

[LogRecord](../package-logging_logging/LogRecord/LogRecord.md) ([Level](../package-logging_logging/Level-class.md) level, String message, String loggerName, [Object error, StackTrace stackTrace, Zone zone, Object object])

   
 


## Properties

##### [error](../package-logging_logging/LogRecord/error.md) &#8594; Object

Associated error (if any) when recording errors messages.   
_final_

##### [hashCode](../package-logging_logging/LogRecord/hashCode.md) &#8594; int

The hash code for this object. [...](../package-logging_logging/LogRecord/hashCode.md)  
_read-only, inherited_

##### [level](../package-logging_logging/LogRecord/level.md) &#8594; [Level](../package-logging_logging/Level-class.md)

   
_final_

##### [loggerName](../package-logging_logging/LogRecord/loggerName.md) &#8594; String

Logger where this record is stored.   
_final_

##### [message](../package-logging_logging/LogRecord/message.md) &#8594; String

   
_final_

##### [object](../package-logging_logging/LogRecord/object.md) &#8594; Object

Non-string message passed to Logger.   
_final_

##### [runtimeType](../package-logging_logging/LogRecord/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [sequenceNumber](../package-logging_logging/LogRecord/sequenceNumber.md) &#8594; int

Unique sequence number greater than all log records created before it.   
_final_

##### [stackTrace](../package-logging_logging/LogRecord/stackTrace.md) &#8594; StackTrace

Associated stackTrace (if any) when recording errors messages.   
_final_

##### [time](../package-logging_logging/LogRecord/time.md) &#8594; DateTime

Time when this record was created.   
_final_

##### [zone](../package-logging_logging/LogRecord/zone.md) &#8594; Zone

Zone of the calling code which resulted in this LogRecord.   
_final_


## Methods

##### [noSuchMethod](../package-logging_logging/LogRecord/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-logging_logging/LogRecord/noSuchMethod.md)  
_inherited_

##### [toString](../package-logging_logging/LogRecord/toString.md)() String

Returns a string representation of this object.   
_override_


## Operators

##### [operator ==](../package-logging_logging/LogRecord/operator_equals.md)(Object other) bool

The equality operator. [...](../package-logging_logging/LogRecord/operator_equals.md)  
_inherited_






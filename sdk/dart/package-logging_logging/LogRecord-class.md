
# LogRecord class


<p>A log entry representation used to propagate information from <a href="../package-logging_logging/Logger-class.md">Logger</a> to
individual handlers.</p>


## Constructors

[LogRecord](../package-logging_logging/LogRecord/LogRecord.md) ([Level](../package-logging_logging/Level-class.md) level, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) message, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) loggerName, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace, [Zone](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Zone-class.html) zone, [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) object])

   
 


## Properties

##### [error](../package-logging_logging/LogRecord/error.md) &#8594; [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)

Associated error (if any) when recording errors messages.   
_final_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [level](../package-logging_logging/LogRecord/level.md) &#8594; [Level](../package-logging_logging/Level-class.md)

   
_final_

##### [loggerName](../package-logging_logging/LogRecord/loggerName.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Logger where this record is stored.   
_final_

##### [message](../package-logging_logging/LogRecord/message.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

   
_final_

##### [object](../package-logging_logging/LogRecord/object.md) &#8594; [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html)

Non-string message passed to Logger.   
_final_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_

##### [sequenceNumber](../package-logging_logging/LogRecord/sequenceNumber.md) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

Unique sequence number greater than all log records created before it.   
_final_

##### [stackTrace](../package-logging_logging/LogRecord/stackTrace.md) &#8594; [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html)

Associated stackTrace (if any) when recording errors messages.   
_final_

##### [time](../package-logging_logging/LogRecord/time.md) &#8594; [DateTime](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/DateTime-class.html)

Time when this record was created.   
_final_

##### [zone](../package-logging_logging/LogRecord/zone.md) &#8594; [Zone](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Zone-class.html)

Zone of the calling code which resulted in this LogRecord.   
_final_


## Methods

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](../package-logging_logging/LogRecord/toString.md)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_override_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_






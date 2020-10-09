
# Logger class


<p>Use a <a href="../package-logging_logging/Logger-class.md">Logger</a> to log debug messages.</p>
<p><a href="../package-logging_logging/Logger-class.md">Logger</a>s are named using a hierarchical dot-separated name convention.</p>


## Constructors

[Logger](../package-logging_logging/Logger/Logger.md) ([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)

Singleton constructor. Calling <code>new Logger(name)</code> will return the same
actual instance whenever it is called with the same string name.   
 _factory_

[Logger.detached](../package-logging_logging/Logger/Logger.detached.md) ([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)

Creates a new detached <a href="../package-logging_logging/Logger-class.md">Logger</a>. [...](../package-logging_logging/Logger/Logger.detached.md)  
 _factory_


## Properties

##### [children](../package-logging_logging/Logger/children.md) &#8594; [Map](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Map-class.html)&lt;[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html), [Logger](../package-logging_logging/Logger-class.md)>

Children in the hierarchy of loggers, indexed by their simple names.   
_final_

##### [fullName](../package-logging_logging/Logger/fullName.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

The full name of this logger, which includes the parent's full name.   
_read-only_

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [level](../package-logging_logging/Logger/level.md) &#8596; [Level](../package-logging_logging/Level-class.md)

Effective level considering the levels established in this logger's
parents (when <a href="../package-logging_logging/hierarchicalLoggingEnabled.md">hierarchicalLoggingEnabled</a> is true).   
_read / write_

##### [name](../package-logging_logging/Logger/name.md) &#8594; [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Simple name of this logger.   
_final_

##### [onRecord](../package-logging_logging/Logger/onRecord.md) &#8594; [Stream](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Stream-class.html)&lt;[LogRecord](../package-logging_logging/LogRecord-class.md)>

Returns a stream of messages added to this <a href="../package-logging_logging/Logger-class.md">Logger</a>. [...](../package-logging_logging/Logger/onRecord.md)  
_read-only_

##### [parent](../package-logging_logging/Logger/parent.md) &#8594; [Logger](../package-logging_logging/Logger-class.md)

Parent of this logger in the hierarchy of loggers.   
_final_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [clearListeners](../package-logging_logging/Logger/clearListeners.md)() void

   


##### [config](../package-logging_logging/Logger/config.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/CONFIG-constant.md">Level.CONFIG</a>.   


##### [fine](../package-logging_logging/Logger/fine.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINE-constant.md">Level.FINE</a>.   


##### [finer](../package-logging_logging/Logger/finer.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINER-constant.md">Level.FINER</a>.   


##### [finest](../package-logging_logging/Logger/finest.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINEST-constant.md">Level.FINEST</a>.   


##### [info](../package-logging_logging/Logger/info.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/INFO-constant.md">Level.INFO</a>.   


##### [isLoggable](../package-logging_logging/Logger/isLoggable.md)([Level](../package-logging_logging/Level-class.md) value) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

Whether a message for <code>value</code>'s level is loggable in this logger.   


##### [log](../package-logging_logging/Logger/log.md)([Level](../package-logging_logging/Level-class.md) logLevel, dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace, [Zone](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Zone-class.html) zone]) void

Adds a log record for a <code>message</code> at a particular <code>logLevel</code> if
<code>isLoggable(logLevel)</code> is true. [...](../package-logging_logging/Logger/log.md)  


##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [severe](../package-logging_logging/Logger/severe.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/SEVERE-constant.md">Level.SEVERE</a>.   


##### [shout](../package-logging_logging/Logger/shout.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/SHOUT-constant.md">Level.SHOUT</a>.   


##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_

##### [warning](../package-logging_logging/Logger/warning.md)(dynamic message, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/WARNING-constant.md">Level.WARNING</a>.   



## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_


## Static Properties

##### [root](../package-logging_logging/Logger/root.md) &#8594; [Logger](../package-logging_logging/Logger-class.md)

Top-level root <a href="../package-logging_logging/Logger-class.md">Logger</a>.   
_final_





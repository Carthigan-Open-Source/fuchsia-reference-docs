
# Logger class

    *<Null safety>*

<p>Use a <a href="../package-logging_logging/Logger-class.md">Logger</a> to log debug messages.</p>
<p><a href="../package-logging_logging/Logger-class.md">Logger</a>s are named using a hierarchical dot-separated name convention.</p>


## Constructors

[Logger](../package-logging_logging/Logger/Logger.md) (String name)

Singleton constructor. Calling <code>new Logger(name)</code> will return the same
actual instance whenever it is called with the same string name.   
 _factory_

[Logger.detached](../package-logging_logging/Logger/Logger.detached.md) (String name)

Creates a new detached <a href="../package-logging_logging/Logger-class.md">Logger</a>. [...](../package-logging_logging/Logger/Logger.detached.md)  
 _factory_


## Properties

##### [children](../package-logging_logging/Logger/children.md) &#8594; Map&lt;String, [Logger](../package-logging_logging/Logger-class.md)>

Children in the hierarchy of loggers, indexed by their simple names.   
_final_

##### [fullName](../package-logging_logging/Logger/fullName.md) &#8594; String

The full name of this logger, which includes the parent's full name.   
_read-only_

##### [hashCode](../package-logging_logging/Logger/hashCode.md) &#8594; int

The hash code for this object. [...](../package-logging_logging/Logger/hashCode.md)  
_read-only, inherited_

##### [level](../package-logging_logging/Logger/level.md) &#8596; [Level](../package-logging_logging/Level-class.md)

Effective level considering the levels established in this logger's
parents (when <a href="../package-logging_logging/hierarchicalLoggingEnabled.md">hierarchicalLoggingEnabled</a> is true).   
_read / write_

##### [name](../package-logging_logging/Logger/name.md) &#8594; String

Simple name of this logger.   
_final_

##### [onRecord](../package-logging_logging/Logger/onRecord.md) &#8594; Stream&lt;[LogRecord](../package-logging_logging/LogRecord-class.md)>

Returns a stream of messages added to this <a href="../package-logging_logging/Logger-class.md">Logger</a>. [...](../package-logging_logging/Logger/onRecord.md)  
_read-only_

##### [parent](../package-logging_logging/Logger/parent.md) &#8594; [Logger](../package-logging_logging/Logger-class.md)

Parent of this logger in the hierarchy of loggers.   
_final_

##### [runtimeType](../package-logging_logging/Logger/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [clearListeners](../package-logging_logging/Logger/clearListeners.md)() void

   


##### [config](../package-logging_logging/Logger/config.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/CONFIG-constant.md">Level.CONFIG</a>.   


##### [fine](../package-logging_logging/Logger/fine.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINE-constant.md">Level.FINE</a>.   


##### [finer](../package-logging_logging/Logger/finer.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINER-constant.md">Level.FINER</a>.   


##### [finest](../package-logging_logging/Logger/finest.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/FINEST-constant.md">Level.FINEST</a>.   


##### [info](../package-logging_logging/Logger/info.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/INFO-constant.md">Level.INFO</a>.   


##### [isLoggable](../package-logging_logging/Logger/isLoggable.md)([Level](../package-logging_logging/Level-class.md) value) bool

Whether a message for <code>value</code>'s level is loggable in this logger.   


##### [log](../package-logging_logging/Logger/log.md)([Level](../package-logging_logging/Level-class.md) logLevel, dynamic message, [Object error, StackTrace stackTrace, Zone zone]) void

Adds a log record for a <code>message</code> at a particular <code>logLevel</code> if
<code>isLoggable(logLevel)</code> is true. [...](../package-logging_logging/Logger/log.md)  


##### [noSuchMethod](../package-logging_logging/Logger/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-logging_logging/Logger/noSuchMethod.md)  
_inherited_

##### [severe](../package-logging_logging/Logger/severe.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/SEVERE-constant.md">Level.SEVERE</a>.   


##### [shout](../package-logging_logging/Logger/shout.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/SHOUT-constant.md">Level.SHOUT</a>.   


##### [toString](../package-logging_logging/Logger/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [warning](../package-logging_logging/Logger/warning.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-logging_logging/Level/WARNING-constant.md">Level.WARNING</a>.   



## Operators

##### [operator ==](../package-logging_logging/Logger/operator_equals.md)(Object other) bool

The equality operator. [...](../package-logging_logging/Logger/operator_equals.md)  
_inherited_


## Static Properties

##### [root](../package-logging_logging/Logger/root.md) &#8594; [Logger](../package-logging_logging/Logger-class.md)

Top-level root <a href="../package-logging_logging/Logger-class.md">Logger</a>.   
_final_





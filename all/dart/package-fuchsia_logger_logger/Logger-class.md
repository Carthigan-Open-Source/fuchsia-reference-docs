
# Logger class

    *<Null safety>*

<p>Use a <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a> to log debug messages.</p>
<p><a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a>s are named using a hierarchical dot-separated name convention.</p>


## Constructors

[Logger](../package-fuchsia_logger_logger/Logger/Logger.md) (String name)

Singleton constructor. Calling <code>new Logger(name)</code> will return the same
actual instance whenever it is called with the same string name.   
 _factory_

[Logger.detached](../package-fuchsia_logger_logger/Logger/Logger.detached.md) (String name)

Creates a new detached <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a>. [...](../package-fuchsia_logger_logger/Logger/Logger.detached.md)  
 _factory_


## Properties

##### [children](../package-fuchsia_logger_logger/Logger/children.md) &#8594; Map&lt;String, [Logger](../package-fuchsia_logger_logger/Logger-class.md)>

Children in the hierarchy of loggers, indexed by their simple names.   
_final_

##### [fullName](../package-fuchsia_logger_logger/Logger/fullName.md) &#8594; String

The full name of this logger, which includes the parent's full name.   
_read-only_

##### [hashCode](../package-fuchsia_logger_logger/Logger/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_logger_logger/Logger/hashCode.md)  
_read-only, inherited_

##### [level](../package-fuchsia_logger_logger/Logger/level.md) &#8596; [Level](../package-fuchsia_logger_logger/Level-class.md)

Effective level considering the levels established in this logger's
parents (when <a href="../package-fuchsia_logger_logger/hierarchicalLoggingEnabled.md">hierarchicalLoggingEnabled</a> is true).   
_read / write_

##### [name](../package-fuchsia_logger_logger/Logger/name.md) &#8594; String

Simple name of this logger.   
_final_

##### [onRecord](../package-fuchsia_logger_logger/Logger/onRecord.md) &#8594; Stream&lt;[LogRecord](../package-fuchsia_logger_logger/LogRecord-class.md)>

Returns a stream of messages added to this <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a>. [...](../package-fuchsia_logger_logger/Logger/onRecord.md)  
_read-only_

##### [parent](../package-fuchsia_logger_logger/Logger/parent.md) &#8594; [Logger](../package-fuchsia_logger_logger/Logger-class.md)

Parent of this logger in the hierarchy of loggers.   
_final_

##### [runtimeType](../package-fuchsia_logger_logger/Logger/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [clearListeners](../package-fuchsia_logger_logger/Logger/clearListeners.md)() void

   


##### [config](../package-fuchsia_logger_logger/Logger/config.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/CONFIG-constant.md">Level.CONFIG</a>.   


##### [fine](../package-fuchsia_logger_logger/Logger/fine.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/FINE-constant.md">Level.FINE</a>.   


##### [finer](../package-fuchsia_logger_logger/Logger/finer.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/FINER-constant.md">Level.FINER</a>.   


##### [finest](../package-fuchsia_logger_logger/Logger/finest.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/FINEST-constant.md">Level.FINEST</a>.   


##### [info](../package-fuchsia_logger_logger/Logger/info.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/INFO-constant.md">Level.INFO</a>.   


##### [isLoggable](../package-fuchsia_logger_logger/Logger/isLoggable.md)([Level](../package-fuchsia_logger_logger/Level-class.md) value) bool

Whether a message for <code>value</code>'s level is loggable in this logger.   


##### [log](../package-fuchsia_logger_logger/Logger/log.md)([Level](../package-fuchsia_logger_logger/Level-class.md) logLevel, dynamic message, [Object error, StackTrace stackTrace, Zone zone]) void

Adds a log record for a <code>message</code> at a particular <code>logLevel</code> if
<code>isLoggable(logLevel)</code> is true. [...](../package-fuchsia_logger_logger/Logger/log.md)  


##### [noSuchMethod](../package-fuchsia_logger_logger/Logger/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_logger_logger/Logger/noSuchMethod.md)  
_inherited_

##### [severe](../package-fuchsia_logger_logger/Logger/severe.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/SEVERE-constant.md">Level.SEVERE</a>.   


##### [shout](../package-fuchsia_logger_logger/Logger/shout.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/SHOUT-constant.md">Level.SHOUT</a>.   


##### [toString](../package-fuchsia_logger_logger/Logger/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [warning](../package-fuchsia_logger_logger/Logger/warning.md)(dynamic message, [Object error, StackTrace stackTrace]) void

Log message at level <a href="../package-fuchsia_logger_logger/Level/WARNING-constant.md">Level.WARNING</a>.   



## Operators

##### [operator ==](../package-fuchsia_logger_logger/Logger/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_logger_logger/Logger/operator_equals.md)  
_inherited_


## Static Properties

##### [root](../package-fuchsia_logger_logger/Logger/root.md) &#8594; [Logger](../package-fuchsia_logger_logger/Logger-class.md)

Top-level root <a href="../package-fuchsia_logger_logger/Logger-class.md">Logger</a>.   
_final_





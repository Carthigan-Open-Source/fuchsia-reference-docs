
# Level class

    *<Null safety>*

<p><a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>s to control logging output. Logging can be enabled to include all
levels above certain <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>. <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a>s are ordered using an integer
value <a href="../package-fuchsia_logger_logger/Level/value.md">Level.value</a>. The predefined <a href="../package-fuchsia_logger_logger/Level-class.md">Level</a> constants below are sorted as
follows (in descending order): <a href="../package-fuchsia_logger_logger/Level/SHOUT-constant.md">Level.SHOUT</a>, <a href="../package-fuchsia_logger_logger/Level/SEVERE-constant.md">Level.SEVERE</a>,
<a href="../package-fuchsia_logger_logger/Level/WARNING-constant.md">Level.WARNING</a>, <a href="../package-fuchsia_logger_logger/Level/INFO-constant.md">Level.INFO</a>, <a href="../package-fuchsia_logger_logger/Level/CONFIG-constant.md">Level.CONFIG</a>, <a href="../package-fuchsia_logger_logger/Level/FINE-constant.md">Level.FINE</a>, <a href="../package-fuchsia_logger_logger/Level/FINER-constant.md">Level.FINER</a>,
<a href="../package-fuchsia_logger_logger/Level/FINEST-constant.md">Level.FINEST</a>, and <a href="../package-fuchsia_logger_logger/Level/ALL-constant.md">Level.ALL</a>.</p>
<p>We recommend using one of the predefined logging levels. If you define your
own level, make sure you use a value between those used in <a href="../package-fuchsia_logger_logger/Level/ALL-constant.md">Level.ALL</a> and
<a href="../package-fuchsia_logger_logger/Level/OFF-constant.md">Level.OFF</a>.</p>


**Implemented types**

- Comparable&lt;[Level](../package-fuchsia_logger_logger/Level-class.md)>





## Constructors

[Level](../package-fuchsia_logger_logger/Level/Level.md) (String name, int value)

   
_const_ 


## Properties

##### [hashCode](../package-fuchsia_logger_logger/Level/hashCode.md) &#8594; int

The hash code for this object. [...](../package-fuchsia_logger_logger/Level/hashCode.md)  
_read-only, override_

##### [name](../package-fuchsia_logger_logger/Level/name.md) &#8594; String

   
_final_

##### [runtimeType](../package-fuchsia_logger_logger/Level/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [value](../package-fuchsia_logger_logger/Level/value.md) &#8594; int

Unique value for this level. Used to order levels, so filtering can
exclude messages whose level is under certain value.   
_final_


## Methods

##### [compareTo](../package-fuchsia_logger_logger/Level/compareTo.md)([Level](../package-fuchsia_logger_logger/Level-class.md) other) int

Compares this object to another <code>Comparable</code> [...](../package-fuchsia_logger_logger/Level/compareTo.md)  
_override_

##### [noSuchMethod](../package-fuchsia_logger_logger/Level/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_logger_logger/Level/noSuchMethod.md)  
_inherited_

##### [toString](../package-fuchsia_logger_logger/Level/toString.md)() String

Returns a string representation of this object.   
_override_


## Operators

##### [operator <](../package-fuchsia_logger_logger/Level/operator_less.md)([Level](../package-fuchsia_logger_logger/Level-class.md) other) bool

   


##### [operator <=](../package-fuchsia_logger_logger/Level/operator_less_equal.md)([Level](../package-fuchsia_logger_logger/Level-class.md) other) bool

   


##### [operator ==](../package-fuchsia_logger_logger/Level/operator_equals.md)(Object other) bool

The equality operator. [...](../package-fuchsia_logger_logger/Level/operator_equals.md)  
_override_

##### [operator >](../package-fuchsia_logger_logger/Level/operator_greater.md)([Level](../package-fuchsia_logger_logger/Level-class.md) other) bool

   


##### [operator >=](../package-fuchsia_logger_logger/Level/operator_greater_equal.md)([Level](../package-fuchsia_logger_logger/Level-class.md) other) bool

   





## Constants

##### [ALL](../package-fuchsia_logger_logger/Level/ALL-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Special key to turn on logging for all levels (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 0).   


##### [CONFIG](../package-fuchsia_logger_logger/Level/CONFIG-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for static configuration messages (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 700).   


##### [FINE](../package-fuchsia_logger_logger/Level/FINE-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for tracing information (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 500).   


##### [FINER](../package-fuchsia_logger_logger/Level/FINER-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for fairly detailed tracing (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 400).   


##### [FINEST](../package-fuchsia_logger_logger/Level/FINEST-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for highly detailed tracing (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 300).   


##### [INFO](../package-fuchsia_logger_logger/Level/INFO-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for informational messages (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 800).   


##### [LEVELS](../package-fuchsia_logger_logger/Level/LEVELS-constant.md) const List&lt;[Level](../package-fuchsia_logger_logger/Level-class.md)>

   


##### [OFF](../package-fuchsia_logger_logger/Level/OFF-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Special key to turn off all logging (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 2000).   


##### [SEVERE](../package-fuchsia_logger_logger/Level/SEVERE-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for serious failures (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 1000).   


##### [SHOUT](../package-fuchsia_logger_logger/Level/SHOUT-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for extra debugging loudness (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 1200).   


##### [WARNING](../package-fuchsia_logger_logger/Level/WARNING-constant.md) const [Level](../package-fuchsia_logger_logger/Level-class.md)

Key for potential problems (<a href="../package-fuchsia_logger_logger/Level/value.md">value</a> = 900).   




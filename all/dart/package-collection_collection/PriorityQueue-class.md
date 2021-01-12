
# PriorityQueue&lt;E> class

    *<Null safety>*

<p>A priority queue is a priority based work-list of elements.</p>
<p>The queue allows adding elements, and removing them again in priority order.
The same object can be added to the queue more than once.
There is no specified ordering for objects with the same priority
(where the <code>comparison</code> function returns zero).</p>
<p>Operations which care about object equality, <a href="../package-collection_collection/PriorityQueue/contains.md">contains</a> and <a href="../package-collection_collection/PriorityQueue/remove.md">remove</a>,
use <code>Object.==</code> for testing equality.
In most situations this will be the same as identity (<code>identical</code>),
but there are types, like <code>String</code>, where users can reasonably expect
distinct objects to represent the same value.
If elements override <code>Object.==</code>, the <code>comparison</code> function must
always give equal objects the same priority,
otherwise <a href="../package-collection_collection/PriorityQueue/contains.md">contains</a> or <a href="../package-collection_collection/PriorityQueue/remove.md">remove</a> might not work correctly.</p>




**Implementers**

- [HeapPriorityQueue](../package-collection_collection/HeapPriorityQueue-class.md)



## Constructors

[PriorityQueue](../package-collection_collection/PriorityQueue/PriorityQueue.md) ([int comparison(E, E)])

Creates an empty <a href="../package-collection_collection/PriorityQueue-class.md">PriorityQueue</a>. [...](../package-collection_collection/PriorityQueue/PriorityQueue.md)  
 _factory_


## Properties

##### [first](../package-collection_collection/PriorityQueue/first.md) &#8594; E

Returns the next element that will be returned by <a href="../package-collection_collection/PriorityQueue/removeFirst.md">removeFirst</a>. [...](../package-collection_collection/PriorityQueue/first.md)  
_read-only_

##### [hashCode](../package-collection_collection/PriorityQueue/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/PriorityQueue/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/PriorityQueue/isEmpty.md) &#8594; bool

Whether the queue is empty.   
_read-only_

##### [isNotEmpty](../package-collection_collection/PriorityQueue/isNotEmpty.md) &#8594; bool

Whether the queue has any elements.   
_read-only_

##### [length](../package-collection_collection/PriorityQueue/length.md) &#8594; int

Number of elements in the queue.   
_read-only_

##### [runtimeType](../package-collection_collection/PriorityQueue/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [unorderedElements](../package-collection_collection/PriorityQueue/unorderedElements.md) &#8594; Iterable&lt;E>

Provides efficient access to all the elements curently in the queue. [...](../package-collection_collection/PriorityQueue/unorderedElements.md)  
_read-only_


## Methods

##### [add](../package-collection_collection/PriorityQueue/add.md)(E element) void

Adds element to the queue. [...](../package-collection_collection/PriorityQueue/add.md)  


##### [addAll](../package-collection_collection/PriorityQueue/addAll.md)(Iterable&lt;E> elements) void

Adds all <code>elements</code> to the queue.   


##### [clear](../package-collection_collection/PriorityQueue/clear.md)() void

Removes all the elements from this queue.   


##### [contains](../package-collection_collection/PriorityQueue/contains.md)(E object) bool

Checks if <code>object</code> is in the queue. [...](../package-collection_collection/PriorityQueue/contains.md)  


##### [noSuchMethod](../package-collection_collection/PriorityQueue/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/PriorityQueue/noSuchMethod.md)  
_inherited_

##### [remove](../package-collection_collection/PriorityQueue/remove.md)(E element) bool

Removes an element of the queue that compares equal to <code>element</code>. [...](../package-collection_collection/PriorityQueue/remove.md)  


##### [removeAll](../package-collection_collection/PriorityQueue/removeAll.md)() Iterable&lt;E>

Removes all the elements from this queue and returns them. [...](../package-collection_collection/PriorityQueue/removeAll.md)  


##### [removeFirst](../package-collection_collection/PriorityQueue/removeFirst.md)() E

Removes and returns the element with the highest priority. [...](../package-collection_collection/PriorityQueue/removeFirst.md)  


##### [toList](../package-collection_collection/PriorityQueue/toList.md)() List&lt;E>

Returns a list of the elements of this queue in priority order. [...](../package-collection_collection/PriorityQueue/toList.md)  


##### [toSet](../package-collection_collection/PriorityQueue/toSet.md)() Set&lt;E>

Return a comparator based set using the comparator of this queue. [...](../package-collection_collection/PriorityQueue/toSet.md)  


##### [toString](../package-collection_collection/PriorityQueue/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [toUnorderedList](../package-collection_collection/PriorityQueue/toUnorderedList.md)() List&lt;E>

Returns a list of the elements of this queue in no specific order. [...](../package-collection_collection/PriorityQueue/toUnorderedList.md)  



## Operators

##### [operator ==](../package-collection_collection/PriorityQueue/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/PriorityQueue/operator_equals.md)  
_inherited_






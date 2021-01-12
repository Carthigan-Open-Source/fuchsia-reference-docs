
# HeapPriorityQueue&lt;E> class

    *<Null safety>*

<p>Heap based priority queue.</p>
<p>The elements are kept in a heap structure,
where the element with the highest priority is immediately accessible,
and modifying a single element takes
logarithmic time in the number of elements on average.</p>
<ul>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/add.md">add</a> and <a href="../package-collection_collection/HeapPriorityQueue/removeFirst.md">removeFirst</a> operations take amortized logarithmic time,
O(log(n)), but may occasionally take linear time when growing the capacity
of the heap.</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/addAll.md">addAll</a> operation works as doing repeated <a href="../package-collection_collection/HeapPriorityQueue/add.md">add</a> operations.</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/first.md">first</a> getter takes constant time, O(1).</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/clear.md">clear</a> and <a href="../package-collection_collection/HeapPriorityQueue/removeAll.md">removeAll</a> methods also take constant time, O(1).</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/contains.md">contains</a> and <a href="../package-collection_collection/HeapPriorityQueue/remove.md">remove</a> operations may need to search the entire
queue for the elements, taking O(n) time.</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/toList.md">toList</a> operation effectively sorts the elements, taking O(n*log(n))
time.</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/toUnorderedList.md">toUnorderedList</a> operation copies, but does not sort, the elements,
and is linear, O(n).</li>
<li>The <a href="../package-collection_collection/HeapPriorityQueue/toSet.md">toSet</a> operation effectively adds each element to the new set, taking
an expected O(n*log(n)) time.</li>
</ul>


**Implemented types**

- [PriorityQueue](../package-collection_collection/PriorityQueue-class.md)&lt;E>





## Constructors

[HeapPriorityQueue](../package-collection_collection/HeapPriorityQueue/HeapPriorityQueue.md) ([int comparison(E, E)])

Create a new priority queue. [...](../package-collection_collection/HeapPriorityQueue/HeapPriorityQueue.md)  
 


## Properties

##### [comparison](../package-collection_collection/HeapPriorityQueue/comparison.md) &#8594; Comparator&lt;E>

The comparison being used to compare the priority of elements.   
_final_

##### [first](../package-collection_collection/HeapPriorityQueue/first.md) &#8594; E

Returns the next element that will be returned by <a href="../package-collection_collection/HeapPriorityQueue/removeFirst.md">removeFirst</a>. [...](../package-collection_collection/HeapPriorityQueue/first.md)  
_read-only, override_

##### [hashCode](../package-collection_collection/PriorityQueue/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/PriorityQueue/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/HeapPriorityQueue/isEmpty.md) &#8594; bool

Whether the queue is empty.   
_read-only, override_

##### [isNotEmpty](../package-collection_collection/HeapPriorityQueue/isNotEmpty.md) &#8594; bool

Whether the queue has any elements.   
_read-only, override_

##### [length](../package-collection_collection/HeapPriorityQueue/length.md) &#8594; int

Number of elements in the queue.   
_read-only, override_

##### [runtimeType](../package-collection_collection/PriorityQueue/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [unorderedElements](../package-collection_collection/HeapPriorityQueue/unorderedElements.md) &#8594; Iterable&lt;E>

Provides efficient access to all the elements curently in the queue. [...](../package-collection_collection/HeapPriorityQueue/unorderedElements.md)  
_read-only, override_


## Methods

##### [add](../package-collection_collection/HeapPriorityQueue/add.md)(E element) void

Adds element to the queue. [...](../package-collection_collection/HeapPriorityQueue/add.md)  
_override_

##### [addAll](../package-collection_collection/HeapPriorityQueue/addAll.md)(Iterable&lt;E> elements) void

Adds all <code>elements</code> to the queue.   
_override_

##### [clear](../package-collection_collection/HeapPriorityQueue/clear.md)() void

Removes all the elements from this queue.   
_override_

##### [contains](../package-collection_collection/HeapPriorityQueue/contains.md)(E object) bool

Checks if <code>object</code> is in the queue. [...](../package-collection_collection/HeapPriorityQueue/contains.md)  
_override_

##### [noSuchMethod](../package-collection_collection/PriorityQueue/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/PriorityQueue/noSuchMethod.md)  
_inherited_

##### [remove](../package-collection_collection/HeapPriorityQueue/remove.md)(E element) bool

Removes an element of the queue that compares equal to <code>element</code>. [...](../package-collection_collection/HeapPriorityQueue/remove.md)  
_override_

##### [removeAll](../package-collection_collection/HeapPriorityQueue/removeAll.md)() Iterable&lt;E>

Removes all the elements from this queue and returns them. [...](../package-collection_collection/HeapPriorityQueue/removeAll.md)  
_override_

##### [removeFirst](../package-collection_collection/HeapPriorityQueue/removeFirst.md)() E

Removes and returns the element with the highest priority. [...](../package-collection_collection/HeapPriorityQueue/removeFirst.md)  
_override_

##### [toList](../package-collection_collection/HeapPriorityQueue/toList.md)() List&lt;E>

Returns a list of the elements of this queue in priority order. [...](../package-collection_collection/HeapPriorityQueue/toList.md)  
_override_

##### [toSet](../package-collection_collection/HeapPriorityQueue/toSet.md)() Set&lt;E>

Return a comparator based set using the comparator of this queue. [...](../package-collection_collection/HeapPriorityQueue/toSet.md)  
_override_

##### [toString](../package-collection_collection/HeapPriorityQueue/toString.md)() String

Returns some representation of the queue. [...](../package-collection_collection/HeapPriorityQueue/toString.md)  
_override_

##### [toUnorderedList](../package-collection_collection/HeapPriorityQueue/toUnorderedList.md)() List&lt;E>

Returns a list of the elements of this queue in no specific order. [...](../package-collection_collection/HeapPriorityQueue/toUnorderedList.md)  
_override_


## Operators

##### [operator ==](../package-collection_collection/PriorityQueue/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/PriorityQueue/operator_equals.md)  
_inherited_






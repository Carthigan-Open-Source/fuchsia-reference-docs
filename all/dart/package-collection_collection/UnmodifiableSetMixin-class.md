
# UnmodifiableSetMixin&lt;E> class

    *<Null safety>*

<p>Mixin class that implements a throwing version of all set operations that
change the Set.</p>


**Implemented types**

- Set&lt;E>


**Implementers**

- [MapKeySet](../package-collection_collection/MapKeySet-class.md)
- [UnionSet](../package-collection_collection/UnionSet-class.md)
- [UnmodifiableSetView](../package-collection_collection/UnmodifiableSetView-class.md)

**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[UnmodifiableSetMixin](../package-collection_collection/UnmodifiableSetMixin/UnmodifiableSetMixin.md) ()

   
 


## Properties

##### [first](../package-collection_collection/UnmodifiableSetMixin/first.md) &#8594; E

Returns the first element. [...](../package-collection_collection/UnmodifiableSetMixin/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/UnmodifiableSetMixin/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableSetMixin/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/UnmodifiableSetMixin/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/UnmodifiableSetMixin/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/UnmodifiableSetMixin/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/UnmodifiableSetMixin/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/UnmodifiableSetMixin/iterator.md) &#8594; Iterator&lt;E>

Provides an iterator that iterates over the elements of this set. [...](../package-collection_collection/UnmodifiableSetMixin/iterator.md)  
_read-only, inherited_

##### [last](../package-collection_collection/UnmodifiableSetMixin/last.md) &#8594; E

Returns the last element. [...](../package-collection_collection/UnmodifiableSetMixin/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/UnmodifiableSetMixin/length.md) &#8594; int

Returns the number of elements in the iterable. [...](../package-collection_collection/UnmodifiableSetMixin/length.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnmodifiableSetMixin/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/UnmodifiableSetMixin/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/UnmodifiableSetMixin/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/UnmodifiableSetMixin/add.md)(E value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [addAll](../package-collection_collection/UnmodifiableSetMixin/addAll.md)(Iterable&lt;E> elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [any](../package-collection_collection/UnmodifiableSetMixin/any.md)(bool test(E element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/any.md)  
_inherited_

##### [cast](../package-collection_collection/UnmodifiableSetMixin/cast.md)&lt;R>() Set&lt;R>

Provides a view of this set as a set of <code>R</code> instances. [...](../package-collection_collection/UnmodifiableSetMixin/cast.md)  
_inherited_

##### [clear](../package-collection_collection/UnmodifiableSetMixin/clear.md)() void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [contains](../package-collection_collection/UnmodifiableSetMixin/contains.md)(Object? value) bool

Returns true if <code>value</code> is in the set.   
_inherited_

##### [containsAll](../package-collection_collection/UnmodifiableSetMixin/containsAll.md)(Iterable&lt;Object?> other) bool

Returns whether this Set contains all the elements of <code>other</code>.   
_inherited_

##### [difference](../package-collection_collection/UnmodifiableSetMixin/difference.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set with the elements of this that are not in <code>other</code>. [...](../package-collection_collection/UnmodifiableSetMixin/difference.md)  
_inherited_

##### [elementAt](../package-collection_collection/UnmodifiableSetMixin/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/UnmodifiableSetMixin/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/UnmodifiableSetMixin/every.md)(bool test(E element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/every.md)  
_inherited_

##### [expand](../package-collection_collection/UnmodifiableSetMixin/expand.md)&lt;T>(Iterable&lt;T> f(E element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/UnmodifiableSetMixin/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/UnmodifiableSetMixin/firstWhere.md)(bool test(E element), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/UnmodifiableSetMixin/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/UnmodifiableSetMixin/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/UnmodifiableSetMixin/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/UnmodifiableSetMixin/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/UnmodifiableSetMixin/forEach.md)(void f(E element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [intersection](../package-collection_collection/UnmodifiableSetMixin/intersection.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set which is the intersection between this set and <code>other</code>. [...](../package-collection_collection/UnmodifiableSetMixin/intersection.md)  
_inherited_

##### [join](../package-collection_collection/UnmodifiableSetMixin/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/UnmodifiableSetMixin/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/UnmodifiableSetMixin/lastWhere.md)(bool test(E element), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/lastWhere.md)  
_inherited_

##### [lookup](../package-collection_collection/UnmodifiableSetMixin/lookup.md)(Object? object) E?

If an object equal to <code>object</code> is in the set, return it. [...](../package-collection_collection/UnmodifiableSetMixin/lookup.md)  
_inherited_

##### [map](../package-collection_collection/UnmodifiableSetMixin/map.md)&lt;T>(T f(E e)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/UnmodifiableSetMixin/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/UnmodifiableSetMixin/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/UnmodifiableSetMixin/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/UnmodifiableSetMixin/remove.md)(Object? value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [removeAll](../package-collection_collection/UnmodifiableSetMixin/removeAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [removeWhere](../package-collection_collection/UnmodifiableSetMixin/removeWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [retainAll](../package-collection_collection/UnmodifiableSetMixin/retainAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [retainWhere](../package-collection_collection/UnmodifiableSetMixin/retainWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_override_

##### [singleWhere](../package-collection_collection/UnmodifiableSetMixin/singleWhere.md)(bool test(E element), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/UnmodifiableSetMixin/skip.md)(int count) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/UnmodifiableSetMixin/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/UnmodifiableSetMixin/skipWhile.md)(bool test(E value)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/UnmodifiableSetMixin/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/UnmodifiableSetMixin/take.md)(int count) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/UnmodifiableSetMixin/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/UnmodifiableSetMixin/takeWhile.md)(bool test(E value)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/UnmodifiableSetMixin/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/UnmodifiableSetMixin/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/UnmodifiableSetMixin/toSet.md)() Set&lt;E>

Creates a <code>Set</code> with the same elements and behavior as this <code>Set</code>. [...](../package-collection_collection/UnmodifiableSetMixin/toSet.md)  
_inherited_

##### [toString](../package-collection_collection/UnmodifiableSetMixin/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [union](../package-collection_collection/UnmodifiableSetMixin/union.md)(Set&lt;E> other) Set&lt;E>

Returns a new set which contains all the elements of this set and <code>other</code>. [...](../package-collection_collection/UnmodifiableSetMixin/union.md)  
_inherited_

##### [where](../package-collection_collection/UnmodifiableSetMixin/where.md)(bool test(E element)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/UnmodifiableSetMixin/where.md)  
_inherited_

##### [whereType](../package-collection_collection/UnmodifiableSetMixin/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/UnmodifiableSetMixin/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)  
_inherited_






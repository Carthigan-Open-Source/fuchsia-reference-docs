
# UnionSet&lt;E> class

    *<Null safety>*

<p>A single set that provides a view of the union over a set of sets.</p>
<p>Since this is just a view, it reflects all changes in the underlying sets.</p>
<p>If an element is in multiple sets and the outer set is ordered, the version
in the earliest inner set is preferred. Component sets are assumed to use
<code>==</code> and <code>hashCode</code> for equality.</p>

**Inheritance**

- Object
- SetBase&lt;E>
- UnionSet


**Mixed in types**

- [UnmodifiableSetMixin](../package-collection_collection/UnmodifiableSetMixin-class.md)&lt;E>


**Available Extensions**

- [IterableComparableExtension](../package-collection_collection/IterableComparableExtension.md)
- [IterableExtension](../package-collection_collection/IterableExtension.md)
- [IterableNullableExtension](../package-collection_collection/IterableNullableExtension.md)


## Constructors

[UnionSet](../package-collection_collection/UnionSet/UnionSet.md) (Set&lt;Set&lt;E>> sets, {bool disjoint: false})

Creates a new set that's a view of the union of all sets in <code>sets</code>. [...](../package-collection_collection/UnionSet/UnionSet.md)  
 

[UnionSet.from](../package-collection_collection/UnionSet/UnionSet.from.md) (Iterable&lt;Set&lt;E>> sets, {bool disjoint: false})

Creates a new set that's a view of the union of all sets in <code>sets</code>. [...](../package-collection_collection/UnionSet/UnionSet.from.md)  
 


## Properties

##### [first](../package-collection_collection/UnionSet/first.md) &#8594; E

Returns the first element. [...](../package-collection_collection/UnionSet/first.md)  
_read-only, inherited_

##### [hashCode](../package-collection_collection/UnmodifiableSetMixin/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnmodifiableSetMixin/hashCode.md)  
_read-only, inherited_

##### [isEmpty](../package-collection_collection/UnionSet/isEmpty.md) &#8594; bool

Returns <code>true</code> if there are no elements in this collection. [...](../package-collection_collection/UnionSet/isEmpty.md)  
_read-only, inherited_

##### [isNotEmpty](../package-collection_collection/UnionSet/isNotEmpty.md) &#8594; bool

Returns true if there is at least one element in this collection. [...](../package-collection_collection/UnionSet/isNotEmpty.md)  
_read-only, inherited_

##### [iterator](../package-collection_collection/UnionSet/iterator.md) &#8594; Iterator&lt;E>

Provides an iterator that iterates over the elements of this set. [...](../package-collection_collection/UnionSet/iterator.md)  
_read-only, override_

##### [last](../package-collection_collection/UnionSet/last.md) &#8594; E

Returns the last element. [...](../package-collection_collection/UnionSet/last.md)  
_read-only, inherited_

##### [length](../package-collection_collection/UnionSet/length.md) &#8594; int

Returns the number of elements in the iterable. [...](../package-collection_collection/UnionSet/length.md)  
_read-only, override_

##### [runtimeType](../package-collection_collection/UnmodifiableSetMixin/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [single](../package-collection_collection/UnionSet/single.md) &#8594; E

Checks that this iterable has only one element, and returns that element. [...](../package-collection_collection/UnionSet/single.md)  
_read-only, inherited_


## Methods

##### [add](../package-collection_collection/UnmodifiableSetMixin/add.md)(E value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [addAll](../package-collection_collection/UnmodifiableSetMixin/addAll.md)(Iterable&lt;E> elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [any](../package-collection_collection/UnionSet/any.md)(bool test(E element)) bool

Checks whether any element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnionSet/any.md)  
_inherited_

##### [cast](../package-collection_collection/UnionSet/cast.md)&lt;R>() Set&lt;R>

Provides a view of this set as a set of <code>R</code> instances. [...](../package-collection_collection/UnionSet/cast.md)  
_inherited_

##### [clear](../package-collection_collection/UnmodifiableSetMixin/clear.md)() void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [contains](../package-collection_collection/UnionSet/contains.md)(Object? element) bool

Returns true if <code>value</code> is in the set.   
_override_

##### [containsAll](../package-collection_collection/UnionSet/containsAll.md)(Iterable&lt;Object?> other) bool

Returns whether this Set contains all the elements of <code>other</code>.   
_inherited_

##### [difference](../package-collection_collection/UnionSet/difference.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set with the elements of this that are not in <code>other</code>. [...](../package-collection_collection/UnionSet/difference.md)  
_inherited_

##### [elementAt](../package-collection_collection/UnionSet/elementAt.md)(int index) E

Returns the <code>index</code>th element. [...](../package-collection_collection/UnionSet/elementAt.md)  
_inherited_

##### [every](../package-collection_collection/UnionSet/every.md)(bool f(E element)) bool

Checks whether every element of this iterable satisfies <code>test</code>. [...](../package-collection_collection/UnionSet/every.md)  
_inherited_

##### [expand](../package-collection_collection/UnionSet/expand.md)&lt;T>(Iterable&lt;T> f(E element)) Iterable&lt;T>

Expands each element of this <code>Iterable</code> into zero or more elements. [...](../package-collection_collection/UnionSet/expand.md)  
_inherited_

##### [firstWhere](../package-collection_collection/UnionSet/firstWhere.md)(bool test(E value), {E orElse()}) E

Returns the first element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnionSet/firstWhere.md)  
_inherited_

##### [fold](../package-collection_collection/UnionSet/fold.md)&lt;T>(T initialValue, T combine(T previousValue, E element)) T

Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value [...](../package-collection_collection/UnionSet/fold.md)  
_inherited_

##### [followedBy](../package-collection_collection/UnionSet/followedBy.md)(Iterable&lt;E> other) Iterable&lt;E>

Returns the lazy concatentation of this iterable and <code>other</code>. [...](../package-collection_collection/UnionSet/followedBy.md)  
_inherited_

##### [forEach](../package-collection_collection/UnionSet/forEach.md)(void f(E element)) void

Applies the function <code>f</code> to each element of this collection in iteration
order.   
_inherited_

##### [intersection](../package-collection_collection/UnionSet/intersection.md)(Set&lt;Object?> other) Set&lt;E>

Returns a new set which is the intersection between this set and <code>other</code>. [...](../package-collection_collection/UnionSet/intersection.md)  
_inherited_

##### [join](../package-collection_collection/UnionSet/join.md)([String separator = ""]) String

Converts each element to a <code>String</code> and concatenates the strings. [...](../package-collection_collection/UnionSet/join.md)  
_inherited_

##### [lastWhere](../package-collection_collection/UnionSet/lastWhere.md)(bool test(E value), {E orElse()}) E

Returns the last element that satisfies the given predicate <code>test</code>. [...](../package-collection_collection/UnionSet/lastWhere.md)  
_inherited_

##### [lookup](../package-collection_collection/UnionSet/lookup.md)(Object? element) E?

If an object equal to <code>object</code> is in the set, return it. [...](../package-collection_collection/UnionSet/lookup.md)  
_override_

##### [map](../package-collection_collection/UnionSet/map.md)&lt;T>(T f(E element)) Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with elements that are created by
calling <code>f</code> on each element of this <code>Iterable</code> in iteration order. [...](../package-collection_collection/UnionSet/map.md)  
_inherited_

##### [noSuchMethod](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnmodifiableSetMixin/noSuchMethod.md)  
_inherited_

##### [reduce](../package-collection_collection/UnionSet/reduce.md)(E combine(E value, E element)) E

Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function. [...](../package-collection_collection/UnionSet/reduce.md)  
_inherited_

##### [remove](../package-collection_collection/UnmodifiableSetMixin/remove.md)(Object? value) bool

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [removeAll](../package-collection_collection/UnmodifiableSetMixin/removeAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [removeWhere](../package-collection_collection/UnmodifiableSetMixin/removeWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [retainAll](../package-collection_collection/UnmodifiableSetMixin/retainAll.md)(Iterable elements) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [retainWhere](../package-collection_collection/UnmodifiableSetMixin/retainWhere.md)(bool test(E)) void

Throws an <code>UnsupportedError</code>;
operations that change the set are disallowed.   
_inherited_

##### [singleWhere](../package-collection_collection/UnionSet/singleWhere.md)(bool test(E value), {E orElse()}) E

Returns the single element that satisfies <code>test</code>. [...](../package-collection_collection/UnionSet/singleWhere.md)  
_inherited_

##### [skip](../package-collection_collection/UnionSet/skip.md)(int n) Iterable&lt;E>

Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements. [...](../package-collection_collection/UnionSet/skip.md)  
_inherited_

##### [skipWhile](../package-collection_collection/UnionSet/skipWhile.md)(bool test(E value)) Iterable&lt;E>

Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied. [...](../package-collection_collection/UnionSet/skipWhile.md)  
_inherited_

##### [take](../package-collection_collection/UnionSet/take.md)(int n) Iterable&lt;E>

Returns a lazy iterable of the <code>count</code> first elements of this iterable. [...](../package-collection_collection/UnionSet/take.md)  
_inherited_

##### [takeWhile](../package-collection_collection/UnionSet/takeWhile.md)(bool test(E value)) Iterable&lt;E>

Returns a lazy iterable of the leading elements satisfying <code>test</code>. [...](../package-collection_collection/UnionSet/takeWhile.md)  
_inherited_

##### [toList](../package-collection_collection/UnionSet/toList.md)({bool growable: true}) List&lt;E>

Creates a <code>List</code> containing the elements of this <code>Iterable</code>. [...](../package-collection_collection/UnionSet/toList.md)  
_inherited_

##### [toSet](../package-collection_collection/UnionSet/toSet.md)() Set&lt;E>

Creates a <code>Set</code> with the same elements and behavior as this <code>Set</code>. [...](../package-collection_collection/UnionSet/toSet.md)  
_override_

##### [toString](../package-collection_collection/UnionSet/toString.md)() String

Returns a string representation of this object.   
_inherited_

##### [union](../package-collection_collection/UnionSet/union.md)(Set&lt;E> other) Set&lt;E>

Returns a new set which contains all the elements of this set and <code>other</code>. [...](../package-collection_collection/UnionSet/union.md)  
_inherited_

##### [where](../package-collection_collection/UnionSet/where.md)(bool f(E element)) Iterable&lt;E>

Returns a new lazy <code>Iterable</code> with all elements that satisfy the
predicate <code>test</code>. [...](../package-collection_collection/UnionSet/where.md)  
_inherited_

##### [whereType](../package-collection_collection/UnionSet/whereType.md)&lt;T>() Iterable&lt;T>

Returns a new lazy <code>Iterable</code> with all elements that have type <code>T</code>. [...](../package-collection_collection/UnionSet/whereType.md)  
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnmodifiableSetMixin/operator_equals.md)  
_inherited_






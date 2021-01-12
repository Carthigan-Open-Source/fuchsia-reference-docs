
# IterableExtension&lt;T> extension
on Iterable&lt;T>


    *<Null safety>*

<p>Extensions that apply to all iterables.</p>
<p>These extensions provide direct access to some of the
algorithms expose by this package,
as well as some generally useful convenience methods.</p>
<p>More specialized extension methods that only apply to
iterables with specific element types include those of
<a href="../package-collection_collection/IterableComparableExtension.md">IterableComparableExtension</a> and <a href="../package-collection_collection/IterableNullableExtension.md">IterableNullableExtension</a>.</p>

## Properties

##### [firstOrNull](../package-collection_collection/IterableExtension/firstOrNull.md) &#8594; T?

The first element, or <code>null</code> if the iterable is empty.   
_read-only_

##### [lastOrNull](../package-collection_collection/IterableExtension/lastOrNull.md) &#8594; T?

The last element, or <code>null</code> if the iterable is empty.   
_read-only_

##### [singleOrNull](../package-collection_collection/IterableExtension/singleOrNull.md) &#8594; T?

The single element of the iterable, or <code>null</code>. [...](../package-collection_collection/IterableExtension/singleOrNull.md)  
_read-only_


## Methods

##### [expandIndexed](../package-collection_collection/IterableExtension/expandIndexed.md)&lt;R>(Iterable&lt;R> expend(int index, T element)) Iterable&lt;R>

Expands each element and index to a number of elements in a new iterable.   


##### [firstWhereIndexedOrNull](../package-collection_collection/IterableExtension/firstWhereIndexedOrNull.md)(bool test(int index, T element)) T?

The first element whose value and index satisfies <code>test</code>. [...](../package-collection_collection/IterableExtension/firstWhereIndexedOrNull.md)  


##### [firstWhereOrNull](../package-collection_collection/IterableExtension/firstWhereOrNull.md)(bool test(T element)) T?

The first element satisfying <code>test</code>, or <code>null</code> if there are none.   


##### [foldIndexed](../package-collection_collection/IterableExtension/foldIndexed.md)&lt;R>(R initialValue, R combine(int index, R previous, T element)) R

Combine the elements with a value and the current index. [...](../package-collection_collection/IterableExtension/foldIndexed.md)  


##### [forEachIndexed](../package-collection_collection/IterableExtension/forEachIndexed.md)(void action(int index, T element)) void

Takes an action for each element. [...](../package-collection_collection/IterableExtension/forEachIndexed.md)  


##### [forEachIndexedWhile](../package-collection_collection/IterableExtension/forEachIndexedWhile.md)(bool action(int index, T element)) void

Takes an action for each element and index as long as desired. [...](../package-collection_collection/IterableExtension/forEachIndexedWhile.md)  


##### [forEachWhile](../package-collection_collection/IterableExtension/forEachWhile.md)(bool action(T element)) void

Takes an action for each element as long as desired. [...](../package-collection_collection/IterableExtension/forEachWhile.md)  


##### [groupFoldBy](../package-collection_collection/IterableExtension/groupFoldBy.md)&lt;K, G>(K keyOf(T element), G combine(G? previous, T element)) Map&lt;K, G>

Groups elements by <code>keyOf</code> then folds the elements in each group. [...](../package-collection_collection/IterableExtension/groupFoldBy.md)  


##### [groupListsBy](../package-collection_collection/IterableExtension/groupListsBy.md)&lt;K>(K keyOf(T element)) Map&lt;K, List&lt;T>>

Groups elements into lists by <code>keyOf</code>.   


##### [groupSetsBy](../package-collection_collection/IterableExtension/groupSetsBy.md)&lt;K>(K keyOf(T element)) Map&lt;K, Set&lt;T>>

Groups elements into sets by <code>keyOf</code>.   


##### [isSorted](../package-collection_collection/IterableExtension/isSorted.md)(Comparator&lt;T> compare) bool

Whether the elements are sorted by the <code>compare</code> ordering. [...](../package-collection_collection/IterableExtension/isSorted.md)  


##### [isSortedBy](../package-collection_collection/IterableExtension/isSortedBy.md)&lt;K extends Comparable&lt;K>>(K keyOf(T element)) bool

Whether the elements are sorted by their <code>keyOf</code> property. [...](../package-collection_collection/IterableExtension/isSortedBy.md)  


##### [isSortedByCompare](../package-collection_collection/IterableExtension/isSortedByCompare.md)&lt;K>(K keyOf(T element), Comparator&lt;K> compare) bool

Whether the elements are <code>compare</code>-sorted by their <code>keyOf</code> property. [...](../package-collection_collection/IterableExtension/isSortedByCompare.md)  


##### [lastWhereIndexedOrNull](../package-collection_collection/IterableExtension/lastWhereIndexedOrNull.md)(bool test(int index, T element)) T?

The last element whose index and value satisfies <code>test</code>. [...](../package-collection_collection/IterableExtension/lastWhereIndexedOrNull.md)  


##### [lastWhereOrNull](../package-collection_collection/IterableExtension/lastWhereOrNull.md)(bool test(T element)) T?

The last element satisfying <code>test</code>, or <code>null</code> if there are none.   


##### [mapIndexed](../package-collection_collection/IterableExtension/mapIndexed.md)&lt;R>(R convert(int index, T element)) Iterable&lt;R>

Maps each element and its index to a new value.   


##### [none](../package-collection_collection/IterableExtension/none.md)(bool test(T)) bool

Whether no element satisfies <code>test</code>. [...](../package-collection_collection/IterableExtension/none.md)  


##### [reduceIndexed](../package-collection_collection/IterableExtension/reduceIndexed.md)(T combine(int index, T previous, T element)) T

Combine the elements with each other and the current index. [...](../package-collection_collection/IterableExtension/reduceIndexed.md)  


##### [sample](../package-collection_collection/IterableExtension/sample.md)(int count, [Random? random]) List&lt;T>

Selects <code>count</code> elements at random from this iterable. [...](../package-collection_collection/IterableExtension/sample.md)  


##### [singleWhereIndexedOrNull](../package-collection_collection/IterableExtension/singleWhereIndexedOrNull.md)(bool test(int index, T element)) T?

The single element satisfying <code>test</code>. [...](../package-collection_collection/IterableExtension/singleWhereIndexedOrNull.md)  


##### [singleWhereOrNull](../package-collection_collection/IterableExtension/singleWhereOrNull.md)(bool test(T element)) T?

The single element satisfying <code>test</code>. [...](../package-collection_collection/IterableExtension/singleWhereOrNull.md)  


##### [sorted](../package-collection_collection/IterableExtension/sorted.md)(Comparator&lt;T> compare) List&lt;T>

Creates a sorted list of the elements of the iterable. [...](../package-collection_collection/IterableExtension/sorted.md)  


##### [sortedBy](../package-collection_collection/IterableExtension/sortedBy.md)&lt;K extends Comparable&lt;K>>(K keyOf(T element)) List&lt;T>

Creates a sorted list of the elements of the iterable. [...](../package-collection_collection/IterableExtension/sortedBy.md)  


##### [sortedByCompare](../package-collection_collection/IterableExtension/sortedByCompare.md)&lt;K>(K keyOf(T element), Comparator&lt;K> compare) List&lt;T>

Creates a sorted list of the elements of the iterable. [...](../package-collection_collection/IterableExtension/sortedByCompare.md)  


##### [splitAfter](../package-collection_collection/IterableExtension/splitAfter.md)(bool test(T element)) Iterable&lt;List&lt;T>>

Splits the elements into chunks before some elements. [...](../package-collection_collection/IterableExtension/splitAfter.md)  


##### [splitAfterIndexed](../package-collection_collection/IterableExtension/splitAfterIndexed.md)(bool test(int index, T element)) Iterable&lt;List&lt;T>>

Splits the elements into chunks after some elements and indices. [...](../package-collection_collection/IterableExtension/splitAfterIndexed.md)  


##### [splitBefore](../package-collection_collection/IterableExtension/splitBefore.md)(bool test(T element)) Iterable&lt;List&lt;T>>

Splits the elements into chunks before some elements. [...](../package-collection_collection/IterableExtension/splitBefore.md)  


##### [splitBeforeIndexed](../package-collection_collection/IterableExtension/splitBeforeIndexed.md)(bool test(int index, T element)) Iterable&lt;List&lt;T>>

Splits the elements into chunks before some elements and indices. [...](../package-collection_collection/IterableExtension/splitBeforeIndexed.md)  


##### [splitBetween](../package-collection_collection/IterableExtension/splitBetween.md)(bool test(T first, T second)) Iterable&lt;List&lt;T>>

Splits the elements into chunks between some elements. [...](../package-collection_collection/IterableExtension/splitBetween.md)  


##### [splitBetweenIndexed](../package-collection_collection/IterableExtension/splitBetweenIndexed.md)(bool test(int index, T first, T second)) Iterable&lt;List&lt;T>>

Splits the elements into chunks between some elements and indices. [...](../package-collection_collection/IterableExtension/splitBetweenIndexed.md)  


##### [whereIndexed](../package-collection_collection/IterableExtension/whereIndexed.md)(bool test(int index, T element)) Iterable&lt;T>

The elements whose value and index satisfies <code>test</code>.   


##### [whereNot](../package-collection_collection/IterableExtension/whereNot.md)(bool test(T element)) Iterable&lt;T>

The elements that do not satisfy <code>test</code>.   


##### [whereNotIndexed](../package-collection_collection/IterableExtension/whereNotIndexed.md)(bool test(int index, T element)) Iterable&lt;T>

The elements whose value and index do not satisfy <code>test</code>.   








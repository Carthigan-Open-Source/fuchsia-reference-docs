
# ListExtensions&lt;E> extension
on List&lt;E>


    *<Null safety>*

<p>Various extensions on lists of arbitrary elements.</p>


## Methods

##### [binarySearch](../package-collection_collection/ListExtensions/binarySearch.md)(E element, int compare(E, E)) int

Returns the index of <code>element</code> in this sorted list. [...](../package-collection_collection/ListExtensions/binarySearch.md)  


##### [binarySearchBy](../package-collection_collection/ListExtensions/binarySearchBy.md)&lt;K extends Comparable&lt;K>>(E element, K keyOf(E element), [int start = 0, int? end]) int

Returns the index of <code>element</code> in this sorted list. [...](../package-collection_collection/ListExtensions/binarySearchBy.md)  


##### [binarySearchByCompare](../package-collection_collection/ListExtensions/binarySearchByCompare.md)&lt;K>(E element, K keyOf(E element), int compare(K, K), [int start = 0, int? end]) int

Returns the index of <code>element</code> in this sorted list. [...](../package-collection_collection/ListExtensions/binarySearchByCompare.md)  


##### [equals](../package-collection_collection/ListExtensions/equals.md)(List&lt;E> other, [[Equality](../package-collection_collection/Equality-class.md)&lt;E> equality = const DefaultEquality()]) bool

Whether <code>other</code> has the same elements as this list. [...](../package-collection_collection/ListExtensions/equals.md)  


##### [expandIndexed](../package-collection_collection/ListExtensions/expandIndexed.md)&lt;R>(Iterable&lt;R> expand(int index, E element)) Iterable&lt;R>

Expands each element and index to a number of elements in a new iterable. [...](../package-collection_collection/ListExtensions/expandIndexed.md)  


##### [forEachIndexed](../package-collection_collection/ListExtensions/forEachIndexed.md)(void action(int index, E element)) void

Takes an action for each element. [...](../package-collection_collection/ListExtensions/forEachIndexed.md)  


##### [forEachIndexedWhile](../package-collection_collection/ListExtensions/forEachIndexedWhile.md)(bool action(int index, E element)) void

Takes an action for each element and index as long as desired. [...](../package-collection_collection/ListExtensions/forEachIndexedWhile.md)  


##### [forEachWhile](../package-collection_collection/ListExtensions/forEachWhile.md)(bool action(E element)) void

Takes an action for each element as long as desired. [...](../package-collection_collection/ListExtensions/forEachWhile.md)  


##### [lowerBound](../package-collection_collection/ListExtensions/lowerBound.md)(E element, int compare(E, E)) int

Returns the index where <code>element</code> should be in this sorted list. [...](../package-collection_collection/ListExtensions/lowerBound.md)  


##### [lowerBoundBy](../package-collection_collection/ListExtensions/lowerBoundBy.md)&lt;K extends Comparable&lt;K>>(E element, K keyOf(E), [int start = 0, int? end]) int

Returns the index where <code>element</code> should be in this sorted list. [...](../package-collection_collection/ListExtensions/lowerBoundBy.md)  


##### [lowerBoundByCompare](../package-collection_collection/ListExtensions/lowerBoundByCompare.md)&lt;K>(E element, K keyOf(E), int compare(K, K), [int start = 0, int? end]) int

Returns the index where <code>element</code> should be in this sorted list. [...](../package-collection_collection/ListExtensions/lowerBoundByCompare.md)  


##### [mapIndexed](../package-collection_collection/ListExtensions/mapIndexed.md)&lt;R>(R convert(int index, E element)) Iterable&lt;R>

Maps each element and its index to a new value.   


##### [reverseRange](../package-collection_collection/ListExtensions/reverseRange.md)(int start, int end) void

Reverses the elements in a range of the list.   


##### [shuffleRange](../package-collection_collection/ListExtensions/shuffleRange.md)(int start, int end, [Random? random]) void

Shuffle a range of elements.   


##### [slice](../package-collection_collection/ListExtensions/slice.md)(int start, [int? end]) [ListSlice](../package-collection_collection/ListSlice-class.md)&lt;E>

A fixed length view of a range of this list. [...](../package-collection_collection/ListExtensions/slice.md)  


##### [sortBy](../package-collection_collection/ListExtensions/sortBy.md)&lt;K extends Comparable&lt;K>>(K keyOf(E element), [int start = 0, int? end]) void

Sorts elements by the natural order of their <code>keyOf</code> property. [...](../package-collection_collection/ListExtensions/sortBy.md)  


##### [sortByCompare](../package-collection_collection/ListExtensions/sortByCompare.md)&lt;K>(K keyOf(E element), int compare(K a, K b), [int start = 0, int? end]) void

Sorts elements by the <code>compare</code> of their <code>keyOf</code> property. [...](../package-collection_collection/ListExtensions/sortByCompare.md)  


##### [sortRange](../package-collection_collection/ListExtensions/sortRange.md)(int start, int end, int compare(E a, E b)) void

Sort a range of elements by <code>compare</code>.   


##### [swap](../package-collection_collection/ListExtensions/swap.md)(int index1, int index2) void

Swaps two elements of this list.   


##### [whereIndexed](../package-collection_collection/ListExtensions/whereIndexed.md)(bool test(int index, E element)) Iterable&lt;E>

The elements whose value and index satisfies <code>test</code>.   


##### [whereNotIndexed](../package-collection_collection/ListExtensions/whereNotIndexed.md)(bool test(int index, E element)) Iterable&lt;E>

The elements whose value and index do not satisfy <code>test</code>.   








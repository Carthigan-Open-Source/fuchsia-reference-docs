
# IterableComparableExtension&lt;T extends Comparable&lt;T>> extension
on Iterable&lt;T>


    *<Null safety>*

<p>Extensions that apply to iterables of <code>Comparable</code> elements.</p>
<p>These operations can assume that the elements have a natural ordering,
and can therefore omit, or make it optional, for the user to provide
a <code>Comparator</code>.</p>

## Properties

##### [max](../package-collection_collection/IterableComparableExtension/max.md) &#8594; T

A maximal element of the iterable. [...](../package-collection_collection/IterableComparableExtension/max.md)  
_read-only_

##### [maxOrNull](../package-collection_collection/IterableComparableExtension/maxOrNull.md) &#8594; T?

A maximal element of the iterable, or <code>null</code> if the iterable is empty.   
_read-only_

##### [min](../package-collection_collection/IterableComparableExtension/min.md) &#8594; T

A minimal element of the iterable. [...](../package-collection_collection/IterableComparableExtension/min.md)  
_read-only_

##### [minOrNull](../package-collection_collection/IterableComparableExtension/minOrNull.md) &#8594; T?

A minimal element of the iterable, or <code>null</code> it the iterable is empty.   
_read-only_


## Methods

##### [isSorted](../package-collection_collection/IterableComparableExtension/isSorted.md)([Comparator&lt;T>? compare]) bool

Whether the elements are sorted by the <code>compare</code> ordering. [...](../package-collection_collection/IterableComparableExtension/isSorted.md)  


##### [sorted](../package-collection_collection/IterableComparableExtension/sorted.md)([Comparator&lt;T>? compare]) List&lt;T>

Creates a sorted list of the elements of the iterable. [...](../package-collection_collection/IterableComparableExtension/sorted.md)  








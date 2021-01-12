
# length property

    *<Null safety>*


int length
  
_inherited_

<p>Returns the number of elements in <a href="../../package-collection_collection/NonGrowableListView-class.md">this</a>.</p>
<p>Counting all elements may involve iterating through all elements and can
therefore be slow.
Some iterables have a more efficient way to find the number of elements.</p>

## Implementation

```dart
@override
int get length => _base.length;
```

length=
(int newLength)  
_inherited_

<p>Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.</p>

## Implementation

```dart
@override
set length(int newLength) => _throw();
```


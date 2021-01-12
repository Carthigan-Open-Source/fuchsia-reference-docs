
# contains method

    *<Null safety>*

- @override

bool contains
(E object)
_override_

<p>Checks if <code>object</code> is in the queue.</p>
<p>Returns true if the element is found.</p>
<p>Uses the <code>Object.==</code> of elements in the queue to check
for whether they are equal to <code>object</code>.
Equal objects objects must have the same priority
according to the <a href="../../package-collection_collection/HeapPriorityQueue/comparison.md">comparison</a> function.
That is, if <code>a == b</code> then <code>comparison(a, b) == 0</code>.
If that is not the case, this check might fail to find
an object.</p>

## Implementation

```dart
@override
bool contains(E object) => _locate(object) >= 0;
```



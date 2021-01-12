
# remove method

    *<Null safety>*

- @override

bool remove
(E element)
_override_

<p>Removes an element of the queue that compares equal to <code>element</code>.</p>
<p>Returns true if an element is found and removed,
and false if no equal element is found.</p>
<p>If the queue contains more than one object equal to <code>element</code>,
only one of them is removed.</p>
<p>Uses the <code>Object.==</code> of elements in the queue to check
for whether they are equal to <code>element</code>.
Equal objects objects must have the same priority
according to the <a href="../../package-collection_collection/HeapPriorityQueue/comparison.md">comparison</a> function.
That is, if <code>a == b</code> then <code>comparison(a, b) == 0</code>.
If that is not the case, this check might fail to find
an object.</p>

## Implementation

```dart
@override
bool remove(E element) {
  var index = _locate(element);
  if (index < 0) return false;
  _modificationCount++;
  var last = _removeLast();
  if (index < _length) {
    var comp = comparison(last, element);
    if (comp <= 0) {
      _bubbleUp(last, index);
    } else {
      _bubbleDown(last, index);
    }
  }
  return true;
}
```



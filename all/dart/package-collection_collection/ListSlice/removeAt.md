
# removeAt method

    *<Null safety>*

- @override

E removeAt
(int index)
_override_

<p>Removes the object at position <code>index</code> from this list.</p>
<p>This method reduces the length of <code>this</code> by one and moves all later objects
down by one position.</p>
<p>Returns the removed object.</p>
<p>The <code>index</code> must be in the range <code>0 ≤ index &lt; length</code>.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list. In that case
the list is not modified.</p>

## Implementation

```dart
@override
E removeAt(int index) {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```



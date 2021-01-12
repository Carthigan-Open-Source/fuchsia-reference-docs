
# removeAt method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L536)
    *<Null safety>*


T removeAt
(int index)
_inherited_

<p>Removes the object at position <code>index</code> from this list.</p>
<p>This method reduces the length of <code>this</code> by one and moves all later objects
down by one position.</p>
<p>Returns the removed object.</p>
<p>The <code>index</code> must be in the range <code>0 ≤ index &lt; length</code>.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list. In that case
the list is not modified.</p>

## Implementation

```dart
E removeAt(int index) {
  E result = this[index];
  _closeGap(index, index + 1);
  return result;
}
```




# removeRange method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L396)
    *<Null safety>*


void removeRange
(int start, int end)
_inherited_

<p>Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive.</p>
<p>The provided range, given by <code>start</code> and <code>end</code>, must be valid.
A range from <code>start</code> to <code>end</code> is valid if <code>0 &lt;= start &lt;= end &lt;= len</code>, where
<code>len</code> is this list's <code>length</code>. The range starts at <code>start</code> and has length
<code>end - start</code>. An empty range (with <code>end == start</code>) is valid.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list. In that case
the list is not modified.</p>

## Implementation

```dart
void removeRange(int start, int end) {
  RangeError.checkValidRange(start, end, this.length);
  if (end > start) {
    _closeGap(start, end);
  }
}
```




# removeRange method

    *<Null safety>*

- @override

void removeRange
(int start, int end)
_override_

<p>Removes the objects in the range <code>start</code> inclusive to <code>end</code> exclusive.</p>
<p>The provided range, given by <code>start</code> and <code>end</code>, must be valid.
A range from <code>start</code> to <code>end</code> is valid if <code>0 &lt;= start &lt;= end &lt;= len</code>, where
<code>len</code> is this list's <code>length</code>. The range starts at <code>start</code> and has length
<code>end - start</code>. An empty range (with <code>end == start</code>) is valid.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list. In that case
the list is not modified.</p>

## Implementation

```dart
@override
void removeRange(int start, int end) {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```



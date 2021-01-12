
# removeLast method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L345)
    *<Null safety>*


T removeLast
()
_inherited_

<p>Pops and returns the last object in this list.</p>
<p>The list must not be empty.</p>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list.</p>

## Implementation

```dart
E removeLast() {
  if (length == 0) {
    throw IterableElementError.noElement();
  }
  E result = this[length - 1];
  length--;
  return result;
}
```



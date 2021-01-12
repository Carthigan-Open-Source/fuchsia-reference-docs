
# clear method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L340)
    *<Null safety>*


void clear
()
_inherited_

<p>Removes all objects from this list;
the length of the list becomes zero.</p>
<p>Throws an <code>UnsupportedError</code>, and retains all objects, if this
is a fixed-length list.</p>

## Implementation

```dart
void clear() {
  this.length = 0;
}
```



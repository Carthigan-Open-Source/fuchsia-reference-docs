
# forEach method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L83)
    *<Null safety>*


void forEach
(void action(E element))
_inherited_

<p>Applies the function <code>f</code> to each element of this collection in iteration
order.</p>

## Implementation

```dart
void forEach(void action(E element)) {
  int length = this.length;
  for (int i = 0; i < length; i++) {
    action(this[i]);
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
}
```



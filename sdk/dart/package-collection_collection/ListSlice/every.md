
# every method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L135)
    *<Null safety>*


bool every
(bool test(E element))
_inherited_

<p>Checks whether every element of this iterable satisfies <code>test</code>.</p>
<p>Checks every element in iteration order, and returns <code>false</code> if
any of them make <code>test</code> return <code>false</code>, otherwise returns <code>true</code>.</p>

## Implementation

```dart
bool every(bool test(E element)) {
  int length = this.length;
  for (int i = 0; i < length; i++) {
    if (!test(this[i])) return false;
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
  return true;
}
```



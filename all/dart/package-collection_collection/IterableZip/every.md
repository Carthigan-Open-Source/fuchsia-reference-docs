
# every method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L351)
    *<Null safety>*


bool every
(bool test(List&lt;T> element))
_inherited_

<p>Checks whether every element of this iterable satisfies <code>test</code>.</p>
<p>Checks every element in iteration order, and returns <code>false</code> if
any of them make <code>test</code> return <code>false</code>, otherwise returns <code>true</code>.</p>

## Implementation

```dart
bool every(bool test(E element)) {
  for (E element in this) {
    if (!test(element)) return false;
  }
  return true;
}
```



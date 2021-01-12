
# any method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L390)
    *<Null safety>*


bool any
(bool test(List&lt;T> element))
_inherited_

<p>Checks whether any element of this iterable satisfies <code>test</code>.</p>
<p>Checks every element in iteration order, and returns <code>true</code> if
any of them make <code>test</code> return <code>true</code>, otherwise returns false.</p>

## Implementation

```dart
bool any(bool test(E element)) {
  for (E element in this) {
    if (test(element)) return true;
  }
  return false;
}
```




# forEach method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L141)
    *<Null safety>*


void forEach
(void f(E element))
_inherited_

<p>Applies the function <code>f</code> to each element of this collection in iteration
order.</p>

## Implementation

```dart
void forEach(void f(E element)) {
  for (E element in this) f(element);
}
```



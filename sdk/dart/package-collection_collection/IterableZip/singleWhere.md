
# singleWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L618)
    *<Null safety>*


List&lt;T> singleWhere
(bool test(List&lt;T> element), {List&lt;T> orElse()})
_inherited_

<p>Returns the single element that satisfies <code>test</code>.</p>
<p>Checks elements to see if <code>test(element)</code> returns true.
If exactly one element satisfies <code>test</code>, that element is returned.
If more than one matching element is found, throws <code>StateError</code>.
If no matching element is found, returns the result of <code>orElse</code>.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
E singleWhere(bool test(E element), {E orElse()?}) {
  late E result;
  bool foundMatching = false;
  for (E element in this) {
    if (test(element)) {
      if (foundMatching) {
        throw IterableElementError.tooMany();
      }
      result = element;
      foundMatching = true;
    }
  }
  if (foundMatching) return result;
  if (orElse != null) return orElse();
  throw IterableElementError.noElement();
}
```



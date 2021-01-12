
# firstWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L573)
    *<Null safety>*


List&lt;T> firstWhere
(bool test(List&lt;T> element), {List&lt;T> orElse()})
_inherited_

<p>Returns the first element that satisfies the given predicate <code>test</code>.</p>
<p>Iterates through elements and returns the first to satisfy <code>test</code>.</p>
<p>If no element satisfies <code>test</code>, the result of invoking the <code>orElse</code>
function is returned.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
E firstWhere(bool test(E element), {E orElse()?}) {
  for (E element in this) {
    if (test(element)) return element;
  }
  if (orElse != null) return orElse();
  throw IterableElementError.noElement();
}
```



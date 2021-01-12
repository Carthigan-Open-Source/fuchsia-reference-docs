
# firstWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L157)
    *<Null safety>*


E firstWhere
(bool test(E element), {E orElse()})
_inherited_

<p>Returns the first element that satisfies the given predicate <code>test</code>.</p>
<p>Iterates through elements and returns the first to satisfy <code>test</code>.</p>
<p>If no element satisfies <code>test</code>, the result of invoking the <code>orElse</code>
function is returned.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
E firstWhere(bool test(E element), {E Function()? orElse}) {
  int length = this.length;
  for (int i = 0; i < length; i++) {
    E element = this[i];
    if (test(element)) return element;
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
  if (orElse != null) return orElse();
  throw IterableElementError.noElement();
}
```



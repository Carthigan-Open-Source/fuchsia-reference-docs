
# singleWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L183)
    *<Null safety>*


E singleWhere
(bool test(E element), {E orElse()})
_inherited_

<p>Returns the single element that satisfies <code>test</code>.</p>
<p>Checks elements to see if <code>test(element)</code> returns true.
If exactly one element satisfies <code>test</code>, that element is returned.
If more than one matching element is found, throws <code>StateError</code>.
If no matching element is found, returns the result of <code>orElse</code>.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
E singleWhere(bool test(E element), {E Function()? orElse}) {
  int length = this.length;
  late E match;
  bool matchFound = false;
  for (int i = 0; i < length; i++) {
    E element = this[i];
    if (test(element)) {
      if (matchFound) {
        throw IterableElementError.tooMany();
      }
      matchFound = true;
      match = element;
    }
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
  if (matchFound) return match;
  if (orElse != null) return orElse();
  throw IterableElementError.noElement();
}
```



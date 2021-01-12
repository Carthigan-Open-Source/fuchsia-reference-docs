
# contains method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L124)
    *<Null safety>*


bool contains
(Object? element)
_inherited_

<p>Returns true if the collection contains an element equal to <code>element</code>.</p>
<p>This operation will check each element in order for being equal to
<code>element</code>, unless it has a more efficient way to find an element
equal to <code>element</code>.</p>
<p>The equality used to determine whether <code>element</code> is equal to an element of
the iterable defaults to the <code>Object.==</code> of the element.</p>
<p>Some types of iterable may have a different equality used for its elements.
For example, a <code>Set</code> may have a custom equality
(see <code>Set.identity</code>) that its <code>contains</code> uses.
Likewise the <code>Iterable</code> returned by a <code>Map.keys</code> call
should use the same equality that the <code>Map</code> uses for keys.</p>

## Implementation

```dart
bool contains(Object? element) {
  int length = this.length;
  for (int i = 0; i < length; i++) {
    if (this[i] == element) return true;
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
  return false;
}
```



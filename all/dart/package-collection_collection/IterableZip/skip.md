
# skip method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L494)
    *<Null safety>*


Iterable&lt;List&lt;T>> skip
(int count)
_inherited_

<p>Returns an <code>Iterable</code> that provides all but the first <code>count</code> elements.</p>
<p>When the returned iterable is iterated, it starts iterating over <code>this</code>,
first skipping past the initial <code>count</code> elements.
If <code>this</code> has fewer than <code>count</code> elements, then the resulting Iterable is
empty.
After that, the remaining elements are iterated in the same order as
in this iterable.</p>
<p>Some iterables may be able to find later elements without first iterating
through earlier elements, for example when iterating a <code>List</code>.
Such iterables are allowed to ignore the initial skipped elements.</p>
<p>The <code>count</code> must not be negative.</p>

## Implementation

```dart
Iterable<E> skip(int count) {
  return SkipIterable<E>(this, count);
}
```



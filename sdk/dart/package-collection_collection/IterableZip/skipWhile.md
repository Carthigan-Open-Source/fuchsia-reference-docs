
# skipWhile method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L510)
    *<Null safety>*


Iterable&lt;List&lt;T>> skipWhile
(bool test(List&lt;T> value))
_inherited_

<p>Returns an <code>Iterable</code> that skips leading elements while <code>test</code> is satisfied.</p>
<p>The filtering happens lazily. Every new <code>Iterator</code> of the returned
iterable iterates over all elements of <code>this</code>.</p>
<p>The returned iterable provides elements by iterating this iterable,
but skipping over all initial elements where <code>test(element)</code> returns
true. If all elements satisfy <code>test</code> the resulting iterable is empty,
otherwise it iterates the remaining elements in their original order,
starting with the first element for which <code>test(element)</code> returns <code>false</code>.</p>

## Implementation

```dart
Iterable<E> skipWhile(bool test(E value)) {
  return SkipWhileIterable<E>(this, test);
}
```



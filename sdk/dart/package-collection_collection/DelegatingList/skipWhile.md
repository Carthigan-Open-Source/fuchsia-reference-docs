
# skipWhile method

    *<Null safety>*

- @override

Iterable&lt;E> skipWhile
(bool test(E))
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
@override
Iterable<E> skipWhile(bool Function(E) test) => _base.skipWhile(test);
```



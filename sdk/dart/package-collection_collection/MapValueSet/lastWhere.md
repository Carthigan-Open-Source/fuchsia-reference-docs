
# lastWhere method

    *<Null safety>*

- @override

V lastWhere
(bool test(V), {V orElse()})
_inherited_

<p>Returns the last element that satisfies the given predicate <code>test</code>.</p>
<p>An iterable that can access its elements directly may check its
elements in any order (for example a list starts by checking the
last element and then moves towards the start of the list).
The default implementation iterates elements in iteration order,
checks <code>test(element)</code> for each,
and finally returns that last one that matched.</p>
<p>If no element satisfies <code>test</code>, the result of invoking the <code>orElse</code>
function is returned.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
@override
E lastWhere(bool Function(E) test, {E Function()? orElse}) =>
    _base.lastWhere(test, orElse: orElse);
```



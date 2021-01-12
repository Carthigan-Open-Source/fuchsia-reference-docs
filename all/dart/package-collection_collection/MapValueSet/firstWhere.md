
# firstWhere method

    *<Null safety>*

- @override

V firstWhere
(bool test(V), {V orElse()})
_inherited_

<p>Returns the first element that satisfies the given predicate <code>test</code>.</p>
<p>Iterates through elements and returns the first to satisfy <code>test</code>.</p>
<p>If no element satisfies <code>test</code>, the result of invoking the <code>orElse</code>
function is returned.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
@override
E firstWhere(bool Function(E) test, {E Function()? orElse}) =>
    _base.firstWhere(test, orElse: orElse);
```



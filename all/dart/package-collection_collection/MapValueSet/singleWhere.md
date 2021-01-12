
# singleWhere method

    *<Null safety>*

- @override

V singleWhere
(bool test(V), {V orElse()})
_inherited_

<p>Returns the single element that satisfies <code>test</code>.</p>
<p>Checks elements to see if <code>test(element)</code> returns true.
If exactly one element satisfies <code>test</code>, that element is returned.
If more than one matching element is found, throws <code>StateError</code>.
If no matching element is found, returns the result of <code>orElse</code>.
If <code>orElse</code> is omitted, it defaults to throwing a <code>StateError</code>.</p>

## Implementation

```dart
@override
E singleWhere(bool Function(E) test, {E Function()? orElse}) {
  return _base.singleWhere(test, orElse: orElse);
}
```



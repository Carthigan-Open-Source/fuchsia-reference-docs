
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(E))
_override_

<p>Removes all elements matched by <code>test</code> from the queue.</p>
<p>The <code>test</code> function must not throw or modify the queue.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(E) test) {
  _base.removeWhere(test);
}
```



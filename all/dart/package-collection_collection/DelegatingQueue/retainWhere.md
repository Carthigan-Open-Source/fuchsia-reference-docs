
# retainWhere method

    *<Null safety>*

- @override

void retainWhere
(bool test(E))
_override_

<p>Removes all elements not matched by <code>test</code> from the queue.</p>
<p>The <code>test</code> function must not throw or modify the queue.</p>

## Implementation

```dart
@override
void retainWhere(bool Function(E) test) {
  _base.retainWhere(test);
}
```



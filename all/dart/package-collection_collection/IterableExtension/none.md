
# none method

    *<Null safety>*


bool none
(bool test(T))


<p>Whether no element satisfies <code>test</code>.</p>
<p>Returns true if no element satisfies <code>test</code>,
and false if at least one does.</p>
<p>Equivalent to <code>iterable.every((x) =&gt; !test(x))</code> or
<code>!iterable.any(test)</code>.</p>

## Implementation

```dart
bool none(bool Function(T) test) {
  for (var element in this) {
    if (test(element)) return false;
  }
  return true;
}
```



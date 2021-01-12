
# toString method

    *<Null safety>*

- @override

String toString
()
_override_

<p>Returns some representation of the queue.</p>
<p>The format isn't significant, and may change in the future.</p>

## Implementation

```dart
@override
String toString() {
  return _queue.take(_length).toString();
}
```



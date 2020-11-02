
# toString method

    *<Null safety>*

- @override

String toString
()
_override_

<p>Returns a string representation of this object.</p>

## Implementation

```dart
@override
String toString() {
  if (message == null)
    return 'ZxStatusException: status = $status';
  else
    return 'ZxStatusException: status = $status, "$message"';
}
```



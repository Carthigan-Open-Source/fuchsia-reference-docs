
# toString method


- @override

[String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html) toString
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



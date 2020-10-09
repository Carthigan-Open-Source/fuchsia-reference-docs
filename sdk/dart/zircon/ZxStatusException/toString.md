
# toString method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) toString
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



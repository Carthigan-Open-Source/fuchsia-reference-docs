
# toString method


- @override

[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) toString
()
_override_

<p>Returns a string representation of this object.</p>

## Implementation

```dart
@override
String toString() {
  if (message == null)
    return &#39;ZxStatusException: status = $status&#39;;
  else
    return &#39;ZxStatusException: status = $status, &quot;$message&quot;&#39;;
}
```



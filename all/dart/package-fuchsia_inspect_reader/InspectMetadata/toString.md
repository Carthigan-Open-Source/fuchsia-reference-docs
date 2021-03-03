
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
  return '''
      InspectMetadata(
        errors: $errors
        file name: $filename
        component url: $componentUrl
        time stamp: $timeStamp
      )
  ''';
}
```



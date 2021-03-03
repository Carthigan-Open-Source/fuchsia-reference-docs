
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
        dataType: $dataType
        metadata: $metadata
        moniker: $moniker
        version: $version
    )
  ''';
}
```



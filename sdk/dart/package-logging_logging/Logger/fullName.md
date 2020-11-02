
# fullName property

    *<Null safety>*


String fullName
  


<p>The full name of this logger, which includes the parent's full name.</p>

## Implementation

```dart
String get fullName =>
    (parent == null || parent.name == '') ? name : '${parent.fullName}.$name';
```



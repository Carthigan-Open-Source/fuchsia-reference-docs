


# uniqueName function






    *[<Null safety>](https://dart.dev/null-safety)*




String uniqueName
(String prefix)



<p>Utility function to Generate unique names for nodes and properties.</p>



## Implementation

```dart
String uniqueName(String prefix) {
  final suffix = _nextSuffix++;
  return '$prefix$suffix';
}
```








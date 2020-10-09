
# missingChild method



void missingChild
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)


<p>Asserts that this Node does not have the named child.</p>

## Implementation

```dart
void missingChild(String name) {
  if (!_valid) {
    return;
  }

  int next = _parent._findNamedValue(name, _index);
  if (next != 0) {
    _parent._addError('Found $name which was expected to be missing');
  }
}
```



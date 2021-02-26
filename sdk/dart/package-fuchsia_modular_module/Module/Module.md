
# Module constructor

    *<Null safety>*



Module()

<p>returns a shared instance of this.</p>

## Implementation

```dart
factory Module() {
  return _module ??= ModuleImpl();
}
```



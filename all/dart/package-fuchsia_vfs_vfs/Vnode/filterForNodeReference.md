
# filterForNodeReference method



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) filterForNodeReference
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) flags)


<p>Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.</p>

## Implementation

```dart
int filterForNodeReference(int flags) {
  if (Flags.isNodeReference(flags)) {
    return flags &amp;
        (openFlagNodeReference | openFlagDirectory | openFlagDescribe);
  }
  return flags;
}
```






# filterForNodeReference method




    *[<Null safety>](https://dart.dev/null-safety)*




dynamic filterForNodeReference
(dynamic flags)





<p>Filter flags when <code>openFlagNodeReference</code> is passed.
This will maintain compatibility with c++ layer.</p>



## Implementation

```dart
OpenFlags filterForNodeReference(OpenFlags flags) {
  if (Flags.isNodeReference(flags)) {
    return flags &
        (openFlagNodeReference | openFlagDirectory | openFlagDescribe);
  }
  return flags;
}
```








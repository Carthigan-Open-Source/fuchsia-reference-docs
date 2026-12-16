


# filterForNodeReference method




    *[<Null safety>](https://dart.dev/null-safety)*




dynamic filterForNodeReference
(dynamic flags)





<p>Filter flags when <code>OpenFlags.nodeReference</code> is passed.
This will maintain compatibility with c++ layer.</p>



## Implementation

```dart
OpenFlags filterForNodeReference(OpenFlags flags) {
  if (Flags.isNodeReference(flags)) {
    return flags &
        (OpenFlags.nodeReference | OpenFlags.directory | OpenFlags.describe);
  }
  return flags;
}
```








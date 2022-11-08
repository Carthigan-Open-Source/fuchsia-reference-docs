


# ctrlDir method




    *[<Null safety>](https://dart.dev/null-safety)*




[PseudoDir](../../package-fuchsia_vfs_vfs/PseudoDir-class.md) ctrlDir
()





<p>return ctrl directory which can be used to publish control information
for /hub and system.</p>



## Implementation

```dart
vfs.PseudoDir ctrlDir() {
  _ensureNotClosed();
  return _ctrl;
}
```








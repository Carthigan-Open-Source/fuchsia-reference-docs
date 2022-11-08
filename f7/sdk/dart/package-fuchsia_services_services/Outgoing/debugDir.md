


# debugDir method




    *[<Null safety>](https://dart.dev/null-safety)*




[PseudoDir](../../package-fuchsia_vfs_vfs/PseudoDir-class.md) debugDir
()





<p>return debug directory which can be used to publish debug info to /hub</p>



## Implementation

```dart
vfs.PseudoDir debugDir() {
  _ensureNotClosed();
  return _debug;
}
```








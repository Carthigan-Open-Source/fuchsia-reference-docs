


# publicDir method




    *[<Null safety>](https://dart.dev/null-safety)*




[PseudoDir](../../package-fuchsia_vfs_vfs/PseudoDir-class.md) publicDir
()





<p>return public directory which usually contains all published services.</p>



## Implementation

```dart
vfs.PseudoDir publicDir() {
  _ensureNotClosed();
  return _public;
}
```








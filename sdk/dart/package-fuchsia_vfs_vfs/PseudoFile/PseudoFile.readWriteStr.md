
# PseudoFile.readWriteStr constructor




PseudoFile.readWriteStr([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) _capacity, [ReadFnStr](../../package-fuchsia_vfs_vfs/ReadFnStr.md) rfn, [WriteFnStr](../../package-fuchsia_vfs_vfs/WriteFnStr.md) wfn)

<p>See <code>#readWrite()</code>.  Wraps the read callback, allowing it to return a <a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html">String</a> instead of a
<a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html">Uint8List</a>.  Wraps the write callback, only allowing valid UTF-8 content to be written into
the file.  Written bytes are converted into a string instance, and the passed to the handler.
In every other aspect behaves just like <code>#readWrite()</code>.</p>

## Implementation

```dart
PseudoFile.readWriteStr(this._capacity, ReadFnStr rfn, WriteFnStr wfn)
    : assert(_capacity > 0),
      assert(rfn != null),
      assert(wfn != null) {
  _readFn = _getReadFn(rfn);
  _writeFn = _getWriteFn(wfn);
}
```




# noSuchMethod method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/object.dart#L109)
    *<Null safety>*


dynamic noSuchMethod
(Invocation invocation)
_inherited_

<p>Invoked when a non-existent method or property is accessed.</p>
<p>Classes can override <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/noSuchMethod.md">noSuchMethod</a> to provide custom behavior.</p>
<p>If a value is returned, it becomes the result of the original invocation.</p>
<p>The default behavior is to throw a <code>NoSuchMethodError</code>.</p>

## Implementation

```dart
@pragma("vm:entry-point")
external dynamic noSuchMethod(Invocation invocation);
```



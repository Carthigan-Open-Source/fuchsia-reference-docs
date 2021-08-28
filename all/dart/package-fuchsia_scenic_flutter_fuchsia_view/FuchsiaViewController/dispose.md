


# dispose method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

Future&lt;void> dispose
()





<p>Dispose the underlying platform view controller.</p>
<p>Destroys the underlying <code>ViewHolderToken</code> and cleans up view resources.</p>



## Implementation

```dart
@override
Future<void> dispose() async {
  if (_viewCreated && !_viewDestroyed) {
    _viewDestroyed = true;

    FuchsiaViewsService.instance.deregister(viewId);
    await FuchsiaViewsService.instance.destroyView(viewId);
  }
}
```








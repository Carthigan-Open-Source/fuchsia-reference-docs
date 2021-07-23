


# onDemand method




    *[<Null safety>](https://dart.dev/null-safety)*




void onDemand
(String name, OnDemandRootFn rootNodeCallback)





<p>Mounts an <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> file at <name>.inspect whose contents are
dynamically created by rootNodeCallback on each read.</name></p>
<p>If methods on this class are called multiple times with the same
name, a unique number will be appended to the name.</p>



## Implementation

```dart
void onDemand(String name, OnDemandRootFn rootNodeCallback);
```








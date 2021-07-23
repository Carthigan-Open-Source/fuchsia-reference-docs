


# describe method




    *[<Null safety>](https://dart.dev/null-safety)*




dynamic describe
()





<p>Return the description of this file.
This function may return null if describing the node fails. In that case, the connection should be closed.</p>



## Implementation

```dart
NodeInfo describe() {
  return NodeInfo.withFile(FileObject(event: null));
}
```








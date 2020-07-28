
# getCompleter method



[Completer](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Completer-class.html) getCompleter
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) txid)


<p>Returns the completer associated with the given response message.</p>
<p>Used by subclasses of <a href="../../package-fidl_fidl/AsyncProxy-class.md">AsyncProxy&lt;T&gt;</a> to retrieve registered completers when
handling response messages.</p>

## Implementation

```dart
Completer getCompleter(int txid) {
  final Completer result = _completerMap.remove(txid);
  if (result == null) {
    proxyError(FidlError(&#39;Message had unknown request id: $txid&#39;));
  }
  return result;
}
```



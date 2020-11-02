
# proxyError method

    *<Null safety>*


void proxyError
([FidlError](../../package-fidl_fidl/FidlError-class.md) error)


<p>close the channel and forwards error to any open completers.</p>

## Implementation

```dart
void proxyError(FidlError error) {
  _close(error);
}
```



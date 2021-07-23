


# connectToServiceWithChannel&lt;T> method




    *[<Null safety>](https://dart.dev/null-safety)*




void connectToServiceWithChannel
&lt;T>([AsyncProxy](../../package-fidl_fidl/AsyncProxy-class.md)&lt;T>? serviceProxy, [Channel](../../zircon/Channel-class.md)? channel)





<p>Connects to the incoming service specified by <code>serviceProxy</code> through the
<code>channel</code> endpoint supplied by the caller.</p>
<p>If the service provider is not willing or able to provide the requested
service, it should close the <code>channel</code>.</p>
<p>If this object is not bound via the <a href="../../package-fuchsia_services_services/Incoming/request.md">request</a> method before
this method is called an <a href="../../package-fuchsia_services_services/IncomingStateException-class.md">IncomingStateException</a> will be thrown.</p>



## Implementation

```dart
void connectToServiceWithChannel<T>(
    AsyncProxy<T>? serviceProxy, Channel? channel) {
  if (serviceProxy == null) {
    throw ArgumentError.notNull('serviceProxy');
  }
  if (channel == null) {
    throw ArgumentError.notNull('channel');
  }
  final String? serviceName = serviceProxy.ctrl.$serviceName;
  if (serviceName == null) {
    throw Exception(
        "${serviceProxy.ctrl.$interfaceName}'s controller.\$serviceName must "
        'not be null. Check the FIDL file for a missing [Discoverable]');
  }
  connectToServiceByNameWithChannel(serviceName, channel);
}
```









# $serviceName property


[String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) $serviceName
  
_final_

<p>The service name associated with <code>T</code>, if any.</p>
<p>Will be set if the <code>[Discoverable]</code> attribute is on the FIDL interface
definition. If set it will be the fully-qualified name of the interface.</p>
<p>This string is typically used with the <code>ServiceProvider</code> interface to
request an implementation of <code>T</code>.</p>

## Implementation

```dart
final String $serviceName


```



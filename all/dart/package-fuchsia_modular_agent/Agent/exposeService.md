
# exposeService&lt;T extends Service> method



void exposeService
&lt;T extends Service>([FutureOr](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/FutureOr-class.html)&lt;T> serviceImpl)


<p>Associate <code>serviceImpl</code> to this <a href="../../package-fuchsia_modular_agent/Agent-class.md">Agent</a> and exposes it to the rest of the
system so that it can be discovered and connected to. Notice that
<code>serviceImpl</code> is of type <code>FutureOr&lt;T&gt;</code>, where <code>T</code> represents the service
type, to enable the ability to wait for any asynchronous operations to
finish before initializing and exposing the service.</p>
<p>Note: Multiple connections will be allowed to this <code>serviceImpl</code>.</p>
<p>Usage example:</p>
<pre class="language-dart"><code>import 'package:fidl_fuchsia_foo/fidl_async.dart' as fidl;
import 'package:fuchsia_modular/agent.dart';
import 'src/foo_service_impl.dart';

void main(List&lt;String&gt; args) {
  Agent().exposeService(FooServiceImpl());
}

class FooServiceImpl extends fidl.FooService { ... }
</code></pre>

## Implementation

```dart
void exposeService&lt;T extends Service&gt;(FutureOr&lt;T&gt; serviceImpl);
```



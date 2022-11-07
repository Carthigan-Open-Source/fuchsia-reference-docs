


# exposeService&lt;T extends Service> method




    *[<Null safety>](https://dart.dev/null-safety)*




void exposeService
&lt;T extends Service>(FutureOr&lt;T> serviceImpl)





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
  final context = ComponentContext.create();
  Agent()..exposeService(FooServiceImpl())..serve(context.outgoing);
  context.outgoing.serveFromStartupInfo();
}

class FooServiceImpl extends fidl.FooService { ... }
</code></pre>



## Implementation

```dart
void exposeService<T extends Service>(FutureOr<T> serviceImpl);
```








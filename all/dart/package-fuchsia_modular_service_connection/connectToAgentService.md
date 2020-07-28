
# connectToAgentService&lt;T> function



void connectToAgentService
&lt;T>([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) agentUrl, [AsyncProxy](../package-fidl_fidl/AsyncProxy-class.md)&lt;T> serviceProxy, {dynamic componentContextProxy})

<p>TODO(fxbug.dev/49976): Remove this once clients have been migrated
to use deprecatedConnectToAgentService().</p>

## Implementation

```dart
void connectToAgentService&lt;T&gt;(String agentUrl, AsyncProxy&lt;T&gt; serviceProxy,
    {fidl_modular.ComponentContextProxy componentContextProxy}) {
  deprecatedConnectToAgentService(
    agentUrl, serviceProxy, componentContextProxy: componentContextProxy);
}
```



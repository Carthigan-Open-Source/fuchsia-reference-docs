


# Agent constructor




    *[<Null safety>](https://dart.dev/null-safety)*



Agent()


<p>Initializes the shared <a href="../../package-fuchsia_modular_agent/Agent-class.md">Agent</a> instance.</p>



## Implementation

```dart
factory Agent() {
  return _agent ??= AgentImpl();
}
```








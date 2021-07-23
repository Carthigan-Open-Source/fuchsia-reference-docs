


# Selector.fromRawSelector constructor




    *[<Null safety>](https://dart.dev/null-safety)*



Selector.fromRawSelector(String rawSelector)


<p>Creates <a href="../../package-fuchsia_inspect_reader/Selector-class.md">Selector</a> from raw selector string.</p>
<p>See <a href="https://fuchsia.dev/reference/fidl/fuchsia.diagnostics#SelectorArgument">https://fuchsia.dev/reference/fidl/fuchsia.diagnostics#SelectorArgument</a>
for raw selector format.</p>



## Implementation

```dart
factory Selector.fromRawSelector(String rawSelector) {
  return Selector._internal(rawSelector: rawSelector);
}
```








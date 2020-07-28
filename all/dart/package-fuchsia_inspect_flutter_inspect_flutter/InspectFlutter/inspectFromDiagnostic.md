
# inspectFromDiagnostic method


- @visibleForTesting

void inspectFromDiagnostic
(dynamic diagnostics, [Node](../../package-fuchsia_inspect_inspect/Node-class.md) parent)
_@visibleForTesting_

<p>Converts an diagnostics tree into a Node tree
Creates a Node with Inspect data based on what
information was in the DiagnosticsNode and attaches
it to the parent</p>

## Implementation

```dart
@visibleForTesting
static void inspectFromDiagnostic(DiagnosticsNode diagnostics, Node parent) {
  &#47;&#47;&#47; Finds the name of the widget and assigns it to the name of the node.
  String name = &#39;&#39;;
  for (DiagnosticsNode diagNode in diagnostics.getProperties()) {
    &#47;&#47;&#47; Used to obtain the name of the widget by checking which
    &#47;&#47;&#47; property is titled &quot;widget&quot;
    if (diagNode.name == &#39;widget&#39;) {
      name = diagNode.value.toString();
      break;
    }
  }

  &#47;&#47; If the name of the child does not exist log it and skip that node
  if(name == &#39;&#39;){
    print(&#39;Name of node cannot be found&#39;);
    return;
  }

  &#47;&#47; Adds a hashcode to the name of the node so that the widgets with the same
  &#47;&#47; names do not get their properties merged.
  var childNode = parent.child(&#39;${name}_${diagnostics.hashCode}&#39;);

  &#47;&#47;&#47; For each property, add the property to the node.
  for (DiagnosticsNode diagNode in diagnostics.getProperties()) {
    &#47;&#47;&#47; If the property isn&#39;t null, then get the name of the property
    &#47;&#47;&#47; and assign its value. The value of the property can be null
    &#47;&#47;&#47; but the property itself cannot be null.
    if (diagNode.name != null) {
      childNode.stringProperty(diagNode.name).setValue(diagNode.toDescription());
    }
  }

  for (DiagnosticsNode diagNode in diagnostics.getChildren()) {
    inspectFromDiagnostic(diagNode, childNode);
  }
}
```



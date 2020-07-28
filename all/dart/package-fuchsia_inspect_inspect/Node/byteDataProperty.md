
# byteDataProperty method



[ByteDataProperty](../../package-fuchsia_inspect_inspect/ByteDataProperty-class.md) byteDataProperty
([String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) name)


<p>Returns a <a href="../../package-fuchsia_inspect_inspect/ByteDataProperty-class.md">ByteDataProperty</a> with <code>name</code> on this node.</p>
<p>If a <a href="../../package-fuchsia_inspect_inspect/ByteDataProperty-class.md">ByteDataProperty</a> with <code>name</code> already exists and is not deleted,
this method returns it.</p>
<p>Otherwise, it creates a new property initialized to the empty
byte data container.</p>
<p>Throws <a href="../../package-fuchsia_inspect_inspect/InspectStateError-class.md">InspectStateError</a> if a non-deleted property with <code>name</code> already exists
but it is not a <a href="../../package-fuchsia_inspect_inspect/ByteDataProperty-class.md">ByteDataProperty</a>.</p>

## Implementation

```dart
ByteDataProperty byteDataProperty(String name) {
  if (_writer == null) {
    return ByteDataProperty.deleted();
  }
  if (_properties.containsKey(name)) {
    if (_properties[name] is! ByteDataProperty) {
      throw InspectStateError(&quot;Can&#39;t create ByteDataProperty named $name;&quot;
          &#39; a different type exists.&#39;);
    }
    return _properties[name];
  }
  return _properties[name] = ByteDataProperty._(name, this, _writer);
}
```



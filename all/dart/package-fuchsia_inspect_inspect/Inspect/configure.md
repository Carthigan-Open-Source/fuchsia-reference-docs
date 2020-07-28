
# configure method



void configure
({[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) vmoSizeBytes})


<p>Optionally configure global settings for inspection.</p>
<p>This may not be called after the first call to Inspect().</p>
<p><code>vmoSizeBytes</code>: Sets the maximum size of the virtual memory object (VMO)
used to store inspection data for this program.
Must be at least 64 bytes.</p>
<p>Throws <a href="../../package-fuchsia_inspect_inspect/InspectStateError-class.md">InspectStateError</a> if called after Inspect(), or <a href="https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/ArgumentError-class.html">ArgumentError</a>
if called with an invalid vmoSizeBytes.</p>

## Implementation

```dart
static void configure({int vmoSizeBytes}) {
  if (_singleton != null) {
    throw InspectStateError(
        &#39;configureInspect cannot be called after factory runs&#39;);
  }
  if (vmoSizeBytes != null) {
    if (vmoSizeBytes &lt; 64) {
      throw ArgumentError(&#39;VMO size must be at least 64 bytes.&#39;);
    }
    vmoSize = vmoSizeBytes;
  }
}
```



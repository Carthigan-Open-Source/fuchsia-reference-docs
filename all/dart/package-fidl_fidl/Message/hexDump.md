
# hexDump method



void hexDump
()



## Implementation

```dart
void hexDump() {
  const int width = 16;
  Uint8List list = Uint8List.view(data.buffer, 0);
  StringBuffer buffer = StringBuffer();
  final RegExp isPrintable = RegExp(r&#39;\w&#39;);
  for (int i = 0; i &lt; data.lengthInBytes; i += width) {
    StringBuffer hex = StringBuffer();
    StringBuffer printable = StringBuffer();
    for (int j = 0; j &lt; width &amp;&amp; i + j &lt; data.lengthInBytes; j++) {
      int v = list[i + j];
      String s = v.toRadixString(16);
      if (s.length == 1)
        hex.write(&#39;0$s &#39;);
      else
        hex.write(&#39;$s &#39;);

      s = String.fromCharCode(v);
      if (isPrintable.hasMatch(s)) {
        printable.write(s);
      } else {
        printable.write(&#39;.&#39;);
      }
    }
    buffer.write(&#39;${hex.toString().padRight(3 * width)} $printable\n&#39;);
  }

  print(&#39;==================================================\n&#39;
      &#39;$buffer&#39;
      &#39;==================================================&#39;);
}
```



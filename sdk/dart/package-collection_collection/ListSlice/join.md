
# join method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L205)
    *<Null safety>*


String join
([String separator = ""])
_inherited_

<p>Converts each element to a <code>String</code> and concatenates the strings.</p>
<p>Iterates through elements of this iterable,
converts each one to a <code>String</code> by calling <code>Object.toString</code>,
and then concatenates the strings, with the
<code>separator</code> string interleaved between the elements.</p>

## Implementation

```dart
String join([String separator = ""]) {
  if (length == 0) return "";
  StringBuffer buffer = StringBuffer()..writeAll(this, separator);
  return buffer.toString();
}
```



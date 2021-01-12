
# compareAsciiUpperCaseNatural function

    *<Null safety>*


int compareAsciiUpperCaseNatural
(String a, String b)

<p>Compares strings <code>a</code> and <code>b</code> according to upper-case
<a href="https://en.wikipedia.org/wiki/Natural_sort_order">natural sort ordering</a>.</p>
<p>ASCII letters are converted to upper case before being compared, like
for <a href="../package-collection_collection/compareAsciiUpperCase.md">compareAsciiUpperCase</a>, then the result is compared like for
<a href="../package-collection_collection/compareNatural.md">compareNatural</a>.</p>
<p>If two strings differ only on the case of ASCII letters, the one with the
capital letter at the first difference will compare as less than the other
string. This tie-breaking ensures that the comparison is a total ordering
on strings</p>

## Implementation

```dart
int compareAsciiUpperCaseNatural(String a, String b) {
  var defaultResult = 0;
  for (var i = 0; i < a.length; i++) {
    if (i >= b.length) return 1;
    var aChar = a.codeUnitAt(i);
    var bChar = b.codeUnitAt(i);
    if (aChar == bChar) continue;
    var aUpperCase = aChar;
    var bUpperCase = bChar;
    if (_lowerCaseA <= aChar && aChar <= _lowerCaseZ) {
      aUpperCase -= _asciiCaseBit;
    }
    if (_lowerCaseA <= bChar && bChar <= _lowerCaseZ) {
      bUpperCase -= _asciiCaseBit;
    }
    if (aUpperCase != bUpperCase) {
      return _compareNaturally(a, b, i, aUpperCase, bUpperCase);
    }
    if (defaultResult == 0) defaultResult = aChar - bChar;
  }
  if (b.length > a.length) return -1;
  return defaultResult.sign;
}
```



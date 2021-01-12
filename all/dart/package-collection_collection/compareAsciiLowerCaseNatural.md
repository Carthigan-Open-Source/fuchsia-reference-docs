
# compareAsciiLowerCaseNatural function

    *<Null safety>*


int compareAsciiLowerCaseNatural
(String a, String b)

<p>Compares strings <code>a</code> and <code>b</code> according to lower-case
<a href="https://en.wikipedia.org/wiki/Natural_sort_order">natural sort ordering</a>.</p>
<p>ASCII letters are converted to lower case before being compared, like
for <a href="../package-collection_collection/compareAsciiLowerCase.md">compareAsciiLowerCase</a>, then the result is compared like for
<a href="../package-collection_collection/compareNatural.md">compareNatural</a>.</p>
<p>If two strings differ only on the case of ASCII letters, the one with the
capital letter at the first difference will compare as less than the other
string. This tie-breaking ensures that the comparison is a total ordering
on strings.</p>

## Implementation

```dart
int compareAsciiLowerCaseNatural(String a, String b) {
  var defaultResult = 0; // Returned if no difference found.
  for (var i = 0; i < a.length; i++) {
    if (i >= b.length) return 1;
    var aChar = a.codeUnitAt(i);
    var bChar = b.codeUnitAt(i);
    if (aChar == bChar) continue;
    var aLowerCase = aChar;
    var bLowerCase = bChar;
    if (_upperCaseA <= aChar && aChar <= _upperCaseZ) {
      aLowerCase += _asciiCaseBit;
    }
    if (_upperCaseA <= bChar && bChar <= _upperCaseZ) {
      bLowerCase += _asciiCaseBit;
    }
    if (aLowerCase != bLowerCase) {
      return _compareNaturally(a, b, i, aLowerCase, bLowerCase);
    }
    if (defaultResult == 0) defaultResult = aChar - bChar;
  }
  if (b.length > a.length) return -1;
  return defaultResult.sign;
}
```



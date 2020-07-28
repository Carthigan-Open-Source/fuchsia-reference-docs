
# DEFAULT_CHANNEL_RIGHTS constant


[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) const DEFAULT_CHANNEL_RIGHTS
  



## Implementation

```dart
static const int DEFAULT_CHANNEL_RIGHTS =
    (RIGHTS_BASIC &amp; (~RIGHT_DUPLICATE)) |
        RIGHTS_IO |
        RIGHT_SIGNAL |
        RIGHT_SIGNAL_PEER


```



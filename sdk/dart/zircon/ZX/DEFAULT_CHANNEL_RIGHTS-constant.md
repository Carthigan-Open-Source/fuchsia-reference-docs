
# DEFAULT_CHANNEL_RIGHTS constant

    *<Null safety>*

int const DEFAULT_CHANNEL_RIGHTS
  



## Implementation

```dart
static const int DEFAULT_CHANNEL_RIGHTS =
    (RIGHTS_BASIC & (~RIGHT_DUPLICATE)) |
        RIGHTS_IO |
        RIGHT_SIGNAL |
        RIGHT_SIGNAL_PEER


```



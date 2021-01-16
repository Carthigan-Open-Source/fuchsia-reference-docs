
# LogRecord constructor

    *<Null safety>*



LogRecord([Level](../../package-fuchsia_logger_logger/Level-class.md) level, String message, String loggerName, [Object error, StackTrace stackTrace, Zone zone, Object object])


## Implementation

```dart
LogRecord(this.level, this.message, this.loggerName,
    [this.error, this.stackTrace, this.zone, this.object])
    : time = DateTime.now(),
      sequenceNumber = LogRecord._nextNumber++;
```



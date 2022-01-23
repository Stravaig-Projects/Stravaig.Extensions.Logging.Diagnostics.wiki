`TimestampLocal` is the timestamp of the log entry in the local time of the machine.

Note: That due to the resolution of the timer, it may be possible for adjacent log entries to have the same timestamp.

e.g.

```csharp
logger.LogInformation("Operation started.");
// Do some work
logger.LogInformation("Operation ended.");
```

In the test:

```csharp
logs[0].TimestampLocal.IsLessThanOrEqualTo(logs[1].TimestampLocal);
```

### See also

* [Shouldly Documentation](https://docs.shouldly.io)
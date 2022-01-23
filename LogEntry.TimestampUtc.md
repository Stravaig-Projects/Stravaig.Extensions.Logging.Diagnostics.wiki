`TimestampLocal` is the timestamp of the log entry in [Coordinated Universal Time (UTC)](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).

Note: That due to the resolution of the timer, it may be possible for adjacent log entries to have the same timestamp.

e.g.

```csharp
logger.LogInformation("Operation started.");
// Do some work
logger.LogInformation("Operation ended.");
```

In the test:

```csharp
logs[0].TimestampUtc.IsLessThanOrEqualTo(logs[1].TimestampUtc);
```

### See also

* [Shouldly Documentation](https://docs.shouldly.io)
The `Sequence` is the unique index number of the log entry within the process. 

**CAUTION** `Sequence` is nondeterministic.

The sequence number may not be the same on each test run, as it increments based on a process wide counter.
* If multiple tests are running at once, the sequence for adjacent log entries in a test may not necessarily increment by one.
* For multi-threaded tests, the sequence may not be the same on each run if two or more threads are logging at once.

e.g.

```csharp
log.LogInformation("Starting the operation.");

if (somethingWentWrong)
  log.LogWarning("The operation failed.");
```

and in the test

```csharp
logs[0].Sequence.ShouldBeLessThan(logs[1].Sequence);
```

This is a bit of a contrived example.

### See also

* [Shouldly Documentation](https://docs.shouldly.io)
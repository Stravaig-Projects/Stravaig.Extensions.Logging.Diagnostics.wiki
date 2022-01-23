The `OriginalMessage` is the message template without the placeholder values filled in.

e.g.

```csharp
log.LogInformation(
  "The operation took {timeMs} to complete.",
  sw.ElapsedMilliseconds);
```

in the test:

```csharp
log.OriginalMessage.ShouldBe("The operation took {timeMs} to complete");
```

### See also

* [Shouldly Documentation](https://docs.shouldly.io)
* [Stopwatch.ElapsedMilliseconds](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch.elapsedmilliseconds?view=net-6.0)
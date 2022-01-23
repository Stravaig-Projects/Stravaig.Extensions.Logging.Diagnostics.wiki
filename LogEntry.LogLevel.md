`LogLevel` is the [`Microsoft.Extensions.Logging.LogLevel` enum](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel?view=dotnet-plat-ext-6.0) that was used in the log.

e.g.

```csharp
logger.LogInformation("Performing the operation");
// Do stuff
if (somethingFailed)
  logger.LogWarning("Operation failed, using default values.");
```

and in the test:

```csharp
logs[0].LogLevel.ShouldBe(LogLevel.Information);
logs[1].LogLevel.ShouldBe(LogLevel.Warning);
```

### See also

* [LogLevel](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loglevel?view=dotnet-plat-ext-6.0)
* [Shouldly Documentation](https://docs.shouldly.io)
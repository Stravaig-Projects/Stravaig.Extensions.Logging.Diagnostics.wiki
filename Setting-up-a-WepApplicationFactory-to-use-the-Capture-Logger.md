The `WithWebHostBuilder` method on the `WebApplicationFactory` allows you to configure the logging. 

* Before setting up the web host, create a `TestCaptureLoggerProvider` in a place accessible from your test
* Then, use the provider in in the `ConfigureLogging` method
* And continue with your test.

After the test is run you can use the `TestCaptureLoggerProvider` to `GetLogEntriesFor<T>()` method to access the log entries that were made in the code under test.

e.g.

```csharp
// Arrange or SetUp portion of test
var logProvider = new TestCaptureLoggerProvider();
using var factory = new WebApplicationFactory<Startup>()
  .WithWebHostBuilder(builder =>
  {
    builder.ConfigureLogging(loggingBuilder =>
    {
       loggingBuilder.AddProvider(logProvider);
    });
  });

// Act : Do what ever you need to run your test

// Assert
var entries = logProvider.GetLogEntriesFor<T>();
// Assert the entries from the logger.
```
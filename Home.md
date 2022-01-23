Stravaig.Extensions.Logging.Diagnostics is a logger for use in tests so that the messages logged can be examined.

## Usage scenarios

* [[Logger injection to class under test]]
* [[Setting up a LoggerFactory]]
* [[Using a LoggerFactory with a static class]]
* [[Setting up a WepApplicationFactory to use the Capture Logger]]


## Principal Classes

### LogEntry

* [[Exception|LogEntry.Exception]]
* [[LogLevel|LogEntry.LogLevel]]

### TestCaptureLogger
* [[GetLogs()|TestCaptureLogger.GetLogs]]
* [[GetLogEntriesWithExceptions()|TestCaptureLogger.GetLogEntriesWithExceptions]]

### TestCaptureLoggerProvider
* GetCategories()
* GetAllLogEntries()
* GetAllLogEntriesWithExceptions()

### Rendering logs

* RenderLogs()

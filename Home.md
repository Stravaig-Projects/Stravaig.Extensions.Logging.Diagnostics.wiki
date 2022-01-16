Stravaig.Extensions.Logging.Diagnostics is a logger for use in tests so that the messages logged can be examined.

## Usage scenarios

* [[Logger injection to class under test]]
* [[Setting up a LoggerFactory]]
* [[Using a LoggerFactory with a static class]]


## Examining the logs

### TestCaptureLogger
* GetLogs()
* GetLogEntriesWithExceptions()

### TestCaptureLoggerProvider
* GetCategories()
* GetAllLogEntries()
* GetAllLogEntriesWithExceptions()

### Rendering logs

* RenderLogs()

# Home

Stravaig.Extensions.Logging.Diagnostics is a logger for use in tests so that the messages logged can be examined.

* ![Build Stravaig.Extensions.Logging.Diagnostics](https://github.com/Stravaig-Projects/Stravaig.Extensions.Logging.Diagnostics/workflows/Build%20Stravaig.Extensions.Logging.Diagnostics/badge.svg) [View Workflows](https://github.com/Stravaig-Projects/Stravaig.Extensions.Logging.Diagnostics/actions)
* ![Nuget](https://img.shields.io/nuget/v/Stravaig.Extensions.Logging.Diagnostics?color=004880&label=nuget%20stable&logo=nuget) [View on NuGet](https://www.nuget.org/packages/Stravaig.Extensions.Logging.Diagnostics)
* ![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/Stravaig.Extensions.Logging.Diagnostics?color=ffffff&label=nuget%20latest&logo=nuget) [View on NuGet](https://www.nuget.org/packages/Stravaig.Extensions.Logging.Diagnostics)

## Usage scenarios

* Logger injection to class under test
* Via a logger factory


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

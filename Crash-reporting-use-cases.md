Crash reports and telemetry helps us greatly in finding any issues in Batch Explorer. Here are a few examples of issues that were fixed by automated crash reporting.

In general any issues marked with the [from telemetry](https://github.com/Azure/BatchExplorer/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22from+telemetry%22) label are coming from telemetry.


# Release 0.18.1 - issue with pool configuration [#1638](https://github.com/Azure/BatchExplorer/issues/1638)

A ``null`` pointer exception caused the pool configuration page to crash and show a blank screen. This error was detected very soon by the telemetry which allowed to push a hot-fix as version 0.18.1 to resolve this issue.

# Release 0.19.1 - issue with job schedule create experience [#1844](https://github.com/Azure/BatchExplorer/issues/1844)
Issue due to a refactor broke the job schedule experience. Crash reporting allow us to detect and resolve this major issue in a short time. This was also bundled with [2 other smaller issues](https://github.com/Azure/BatchExplorer/issues?q=is%3Aissue+label%3A%22from+telemetry%22+milestone%3A0.19.1) found with crash reporting
Crash reports and telemetry helps us greatly in finding any issues in Batch Explorer. Here is a few examples of issues that were fixed by automated crash reporting.

In general any issues mark with the [from telemetry](https://github.com/Azure/BatchExplorer/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22from+telemetry%22) label are coming from telemetry.


# Release 0.18.1 issue with pool configuration [#1638](https://github.com/Azure/BatchExplorer/issues/1638)

A null pointer exception caused the pool configuration page to crash and show a blank screen. This error was detected very soon by the telemetry which allowed to push a hot fix as version 0.18.1 to resolve this issue.
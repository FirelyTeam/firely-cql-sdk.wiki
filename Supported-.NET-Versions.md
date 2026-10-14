# Supported .NET Versions

This page records which .NET target frameworks the Firely CQL SDK supports, and announcements about changes to that set.

## Current support matrix

| CQL SDK | Target frameworks |
| --- | --- |
| 2.x | `net8.0`, `net10.0` |

## Announcement: end of .NET 8 support for CQL SDK 2.x

**.NET 8 reaches End of Support on 10 November 2026.** After that date Microsoft provides no further security updates, servicing releases or technical support for .NET 8, and **CQL SDK 2.x no longer supports .NET 8**.

From 10 November 2026 onward:

- .NET 8 is an unsupported runtime for CQL SDK 2.x.
- No further compatibility validation or issue resolution is provided for .NET 8.
- Applications using CQL SDK 2.x on .NET 8 should move to a supported .NET release before this date.

Microsoft's current LTS release is .NET 10. See the [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) for lifecycle dates.

The full announcement is in [discussion #1426](https://github.com/FirelyTeam/firely-cql-sdk/discussions/1426). The work to remove .NET 8 from the build is tracked in [issue #1427](https://github.com/FirelyTeam/firely-cql-sdk/issues/1427).

## .NET 11

[.NET 11 reaches GA on 10 November 2026](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), the same day .NET 8 reaches end of support, and is a Standard Term Support release with 24 months of support.

**The CQL SDK will not add a `net11.0` target at this time.** This was investigated alongside the removal of `net8.0` and deliberately ruled out, not deferred by default.

**Applications running on .NET 11 are not blocked.** .NET 11 can consume the SDK's `net10.0` target, so there is nothing to wait for in order to run on it. What is absent is a `net11.0`-specific build, not support for the runtime.

The reason is a dependency: UCUM quantity arithmetic produces different results on .NET 11 than on .NET 10, because [a documented .NET 11 change to `decimal` conversions](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/decimal-biginteger-floating-point-conversions) no longer masks a precision loss in `Fhir.Metrics`. Since that affects evaluation results, adding the target before it is fixed would mean shipping a build that computes different answers. Tracked in [issue #1812](https://github.com/FirelyTeam/firely-cql-sdk/issues/1812) and upstream in [FirelyTeam/Fhir.Metrics#45](https://github.com/FirelyTeam/Fhir.Metrics/issues/45).

This page will be updated if that changes.

## Related

- [.NET and .NET Core Support Policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- Microsoft: [.NET 8 and .NET 9 will reach End of Support on November 10, 2026](https://devblogs.microsoft.com/dotnet/dotnet-8-9-end-of-support/)
- [Creating Tags and Releases](https://github.com/FirelyTeam/firely-cql-sdk/wiki/Creating-Tags-and-Releases)

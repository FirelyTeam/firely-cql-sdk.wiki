# Supported .NET Versions

This page records which .NET target frameworks the Firely CQL SDK supports, and announcements about changes to that set.

## Current support matrix

| CQL SDK | Target frameworks |
| --- | --- |
| 2.19.0 and later | `net10.0` |
| 2.18.0 and earlier | `net8.0`, `net10.0` |

## .NET 8 support has ended

**.NET 8 reached End of Support on 10 November 2026, and CQL SDK 2.x no longer supports it.** Microsoft provides no further security updates, servicing releases or technical support for .NET 8.

- **2.18.0 is the last release with a `net8.0` target.** From 2.19.0 the SDK targets `net10.0` only.
- **No further compatibility validation or issue resolution is provided for .NET 8**, including for 2.18.0 and earlier running on it.
- **Applications still on .NET 8 must move to .NET 10 to take 2.19.0 or later.** .NET 10 is Microsoft's current LTS release; see the [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) for lifecycle dates.

The announcement is in [discussion #1426](https://github.com/FirelyTeam/firely-cql-sdk/discussions/1426). The `net8.0` target was removed in [pull request #1810](https://github.com/FirelyTeam/firely-cql-sdk/pull/1810), for [issue #1427](https://github.com/FirelyTeam/firely-cql-sdk/issues/1427).

## .NET 11

[.NET 11 reached GA on 10 November 2026](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), the same day .NET 8 reached end of support. It is a Standard Term Support release with 24 months of support.

**The CQL SDK will not add a `net11.0` target at this time.** This was investigated alongside the removal of `net8.0` and deliberately ruled out, not deferred by default.

**Applications running on .NET 11 are not blocked.** .NET 11 can consume the SDK's `net10.0` target, so there is nothing to wait for in order to run on it. What is absent is a `net11.0`-specific build, not support for the runtime.

The reason is a dependency: UCUM quantity arithmetic produces different results on .NET 11 than on .NET 10, because [a documented .NET 11 change to `decimal` conversions](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/decimal-biginteger-floating-point-conversions) no longer masks a precision loss in `Fhir.Metrics`. Since that affects evaluation results, adding the target before it is fixed would mean shipping a build that computes different answers. Tracked in [issue #1812](https://github.com/FirelyTeam/firely-cql-sdk/issues/1812) and upstream in [FirelyTeam/Fhir.Metrics#45](https://github.com/FirelyTeam/Fhir.Metrics/issues/45).

This page will be updated if that changes.

## Related

- [.NET and .NET Core Support Policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- Microsoft: [.NET 8 and .NET 9 will reach End of Support on November 10, 2026](https://devblogs.microsoft.com/dotnet/dotnet-8-9-end-of-support/)
- [Creating Tags and Releases](https://github.com/FirelyTeam/firely-cql-sdk/wiki/Creating-Tags-and-Releases)

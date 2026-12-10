# Versioning

The Firely CQL SDK does **not** use Semantic Versioning. It uses
[EffVer](https://jacobtomlinson.dev/effver/) - Intended Effort Versioning - where each digit
answers *how much work will this cost me to adopt?* rather than *what kind of change is it?*

`MACRO.MESO.MICRO`

| Digit | Signals to a consumer |
| --- | --- |
| **MACRO** | "This is a new generation of the SDK - set aside real time to upgrade." We bump this digit **only as a deliberate decision**, when we rethink the SDK and roll out major changes. It is never a side effect of any individual change, however breaking that change is. |
| **MESO** | "Some small effort may be required to make sure this version works for you." |
| **MICRO** | "This change doesn't intend for you to need to do anything." |

The canonical rules - what triggers each digit, what never affects the version, how pre-release
suffixes fit, and where this deviates from EffVer as published - live in the repository at
[docs/versioning.md](https://github.com/FirelyTeam/firely-cql-sdk/blob/develop/docs/versioning.md).
**That document is authoritative; this page covers only the mechanics of tagging and releasing.**

Two things differ from SemVer intuition and catch people out: a **bug fix can force a MESO bump**
when it changes CQL evaluation results or the code generator version, and **new public API arrives
in MICRO releases**, since additions cost existing consumers nothing.

Pre-release identifiers keep SemVer 2.0 syntax (`alpha.N`, `beta.N`, `rc.N`), because NuGet's
ordering and opt-in resolution depend on it. Decide the level first, then append the suffix:
`VersionPrefix` always names the version you intend to ship.

A MACRO bump is the one case where the number is settled up front. Because starting a new SDK
generation is a decision we take rather than a cost we measure, we can open that generation in
alpha - `3.0.0-alpha.1` - before knowing how much work the finished release will ask of anyone, and
the leading digit stays put even if that work turns out to be small. This is how the `2.x` line
began: `v2.0.0-alpha` was tagged more than a year before the first `2.x` final release.

Note that `GeneratorToolVersion` is a **separate scale** and *does* follow SemVer. Do not conflate
the two.

## Versioning Strategy Example

| Stage | Version | Notes |
| --- | --- | --- |
| Alpha | `1.2.0-alpha.1` | Early preview with incomplete features; used for internal testing and experimentation. Expect instability and frequent changes.
| Beta | `1.2.0-beta.1` | Feature-complete but still undergoing significant testing. Suitable for external testers and early adopters. May contain known issues.
| Release Candidate | `1.2.0-rc.1` | Versioning a project as a Release Candidate (RC) is an important step in signaling that your software is feature-complete and nearing final release, but still undergoing final testing.
| Final Release | `1.2.0` | Stable, production-ready version. All major bugs resolved and thoroughly tested. This is the version recommended for general use.

## NuGet Considerations

Pre-release versions (like -rc.1) are not installed by default unless explicitly requested.
Use dotnet pack to generate the .nupkg with the correct version.
Consumers must specify --prerelease when installing via CLI.

### What Are `VersionPrefix` and `VersionSuffix`?

These two properties combine to form the full `Version` used by NuGet and other tools:

```xml
<PropertyGroup>
  <VersionPrefix>1.2.0</VersionPrefix>
  <VersionSuffix>rc.1</VersionSuffix>
</PropertyGroup>
```

This results in:

```plaintext
Version = 1.2.0-rc.1
```

# Updating Version and Releasing

## Before You Start

* Before you start, ensure all PR's are merged to the current development branch
* Note the Firely .NET SDK version used in the VONK CQL Plugin - property `FhirNetApiVersion` in [Vonk's Directory.Packages.props](https://github.com/FirelyTeam/Vonk/blob/develop/Directory.Packages.props) - and compare it with `FirelyNetVersion` in [our Directory.Packages.props](https://github.com/FirelyTeam/firely-cql-sdk/blob/develop/Directory.Packages.props). **Ours being higher is expected, not a problem to fix** - see [Firely .NET SDK version and Vonk](#firely-net-sdk-version-and-vonk) below.
* You will need permissions to create Tags and Releases
* **[NEW] Move all public api lines from the Unshipped to Shipped txt files**
* Consolidate the release-note fragments under [docs/releases/vnext/](https://github.com/FirelyTeam/firely-cql-sdk/tree/develop/docs/releases/vnext) into the new versioned release note, then delete them. `vnext-release-notes.md` has been a static pointer doc since #1445 and is not edited.

## Update Version

To update the version in the .NET assemblies follow these steps.
Refer to this example PR [852](https://github.com/FirelyTeam/firely-cql-sdk/pull/852) which upgrades to `2.1.0-beta.1`. (Note that before this, the versioning was done incorrectly on the alpha releases)

1. **Decide the version level first.** Apply [docs/versioning.md](https://github.com/FirelyTeam/firely-cql-sdk/blob/develop/docs/versioning.md) and record which trigger fired in the version-bump PR's description. The release notes do not discuss the version level. Do not justify the level by what previous releases did - the history is inconsistent, so precedent proves nothing.

1. Start by creating an issue on the backlog.

1. Check out the latest repo and create a branch

1. Update `VersionPrefix` in **every** `*.props` file that declares it - currently `cql-sdk.props` and `Demo/cql-demo.props` - plus `VersionSuffix` for a pre-release, e.g.

    ```xml
    <PropertyGroup>
      <VersionPrefix>1.2.0</VersionPrefix>
      <VersionSuffix>rc.1</VersionSuffix>
    </PropertyGroup>
    ```

1. Check `FirelyNetVersion` against Vonk, but **do not copy Vonk's value into ours** - see [Firely .NET SDK version and Vonk](#firely-net-sdk-version-and-vonk) below. Record both versions in the release notes and carry on.

1. Update the version number in the main README.md

### Firely .NET SDK version and Vonk

`FirelyNetVersion` lives in the root [Directory.Packages.props](https://github.com/FirelyTeam/firely-cql-sdk/blob/develop/Directory.Packages.props), which since central package management was adopted is the **single source of truth for every external package version**. It is no longer in `cql-base.props` or `cql-demo.props`, and projects no longer carry a `Version` attribute on `PackageReference` at all.

An older version of this page said to copy `FhirNetApiVersion` from Vonk into our value. **Do not do that** - it would lower our version. The relationship is a floor tied to adoption, not continuous equality:

* The CQL SDK moves first. Vonk moves to our version as part of upgrading the CQL SDK, so the two converge at adoption and differ in between. **Finding ours higher than Vonk's is the normal state and is not a reason to change, delay or revert anything.**
* What must hold is at Vonk's adoption moment: `Hl7.Cql.Fhir` declares `Hl7.Fhir.Base >= FirelyNetVersion`, and Vonk pins `Hl7.Fhir.Base` directly, so when Vonk bumps `FirelyCqlVersion` its `FhirNetApiVersion` must already be at or above ours, or NuGet reports a package downgrade.

So the release-time action is to **record** both versions in the release notes, not to reconcile them. The consumer-facing consequence worth stating there: a host that pins the Firely .NET SDK directly has to move that pin in the same step as the CQL SDK upgrade, not afterwards.

1. Commit the branch and pull and merge it. Important: You cannot deploy Releases from a Pull Request itself.

## Tagging 

Before creating a Release, you have to first create a Tag.

The next step is to tag a commit with a version number. After completing the steps above, continue as follows:

1. Find the commit version that you want the new release on.

1. On your local environment open a command prompt in your folder containing the repo, then run these commands (replace the {tags}):

    1. Optional: To check the current list of tags in the repo 
    ```cmd
    git tag --list 
    ```
    1. Make sure you're on the "develop" branch or your repo with the latest commit. Then capture the commit ID for the next step
    ```cmd
    git rev-parse HEAD
    ```
    1. Create a new tag for a specific commit id, and with an optional message. In our case, just make it the same as the version
    ```cmd
    git tag -a v{version} {commit-id}  -m "{version}"
    ```
    1. Push the new tag to the remote repo. You will need permissions for this.
    ```cmd
    git push origin v{version}
    ```

## Releasing

Note: versioned release notes live in [docs/releases/](https://github.com/FirelyTeam/firely-cql-sdk/tree/develop/docs/releases). Paste the new document's content into the GitHub Release body.

After pushing the new tag from above, manually create a release for it:

1. In GitHub, go to [Tags](https://github.com/FirelyTeam/firely-cql-sdk/tags),  click `...` on the tag you're interested to release and click `Create Release`

1. Click the `Generate Release Notes` button, and add additional comments as necessary

    1. For pre-releases (alpha, beta, release candidates), tick the checkbox for `Pre-release`

    1. For final releases that should become the latest release shown on the repo homepage, tick the checkbox for `Latest Release`

1. Wait for [pipeline](https://dev.azure.com/firely/firely-net-sdk/_build?definitionId=143&_a=summary) to build

1. ⚠️ Before proceeding with the next step, certificates need to be pushed to the NuGet server. Only Firely DevOps Admin can do this, so they need to be instructed to do this and revert

1. Click `Approve` on the last `Deploy packages to Nuget` step

1. A few minutes may pass before the Nuget package is visible.

1. **Move the demos to the new release.** Once the packages show on nuget.org, open a PR in
   [firely-cql-sdk-demos](https://github.com/FirelyTeam/firely-cql-sdk-demos) that sets
   `CqlSdkVersion` in its [Directory.Packages.props](https://github.com/FirelyTeam/firely-cql-sdk-demos/blob/main/Directory.Packages.props)
   to the released version. If the release raised `FirelyNetVersion`, raise the demos' `FirelyNetVersion`
   to at least the same value, or restore reports a package downgrade. Merge the PR once the demos' CI
   is green. A demo that fails against the release is a regression in the release: file it in this repository.

1. **Announce the release internally.** Post the released version number together with the release
   notes' `tl;dr` section to the **Firely Release** Slack channel. The `tl;dr` exists for exactly
   this purpose - breaking changes, required migrations and highlights in three lines - so paste it
   as written rather than re-summarising it.

    ⚠️ This channel is **internal to Firely**. It is not a substitute for the GitHub Release, which
    remains the public record; it is how the rest of Firely - Vonk/Firely Server in particular,
    which pins this SDK - finds out that a new version is available and whether it needs anything
    of them.

## Nuget Packages

* [Hl7.Cql (contains everything)](https://www.nuget.org/packages/Hl7.Cql)
* Runtime
  * [Hl7.Cql.Iso8601](https://www.nuget.org/packages/Hl7.Cql.Iso8601)
  * [HL7.Cql.Abstractions](https://www.nuget.org/packages/HL7.Cql.Abstractions)
  * [Hl7.Cql.Runtime](https://www.nuget.org/packages/Hl7.Cql.Runtime)
* Model
  * [Hl7.Cql.Model](https://www.nuget.org/packages/Hl7.Cql.Model)
  * [Hl7.Cql.Fhir](https://www.nuget.org/packages/Hl7.Cql.Fhir)
* CQL to ELM
  * [Hl7.Cql.Elm](https://www.nuget.org/packages/Hl7.Cql.Elm)
  * [Hl7.Cql.CqlToElm.Grammar](https://www.nuget.org/packages/Hl7.Cql.CqlToElm.Grammar)
  * [Hl7.Cql.CqlToElm](https://www.nuget.org/packages/Hl7.Cql.CqlToElm)
* ELM to C#/.NET
  * [Hl7.Cql.Compiler](https://www.nuget.org/packages/Hl7.Cql.Compiler)
  * [Hl7.Cql.CodeGeneration.NET](https://www.nuget.org/packages/Hl7.Cql.CodeGeneration.NET)
* Packaging
  * [Hl7.Cql.Packaging](https://www.nuget.org/packages/Hl7.Cql.Packaging)
  * [Hl7.Cql.Packager](https://www.nuget.org/packages/Hl7.Cql.Packager)
* Invocation
  * [Hl7.Cql.Invocation](https://www.nuget.org/packages/Hl7.Cql.Invocation)

How those projects depend on one another, grouped by the solution folder each sits in. An arrow
points from a project to a project it references; references that are implied transitively are left
out, so each arrow is a reference the project declares and does not already get through another.

Mermaid source: [Creating-Tags-and-Releases.project-dependencies.mmd](https://raw.githubusercontent.com/wiki/FirelyTeam/firely-cql-sdk/diagrams/Creating-Tags-and-Releases.project-dependencies.mmd)

![Firely CQL SDK project dependencies](https://raw.githubusercontent.com/wiki/FirelyTeam/firely-cql-sdk/diagrams/Creating-Tags-and-Releases.project-dependencies.svg)

Nodes are named after the *project*. Three of them publish under a package id you cannot derive from
that name: `Cql.Firely` ships as `Hl7.Cql.Fhir`, `Cql.Grammar` as `Hl7.Cql.CqlToElm.Grammar`, and
`PackagerCLI` as `Hl7.Cql.Packager`.

# References

* Creating Releases for [firely-net-sdk](https://github.com/FirelyTeam/firely-net-sdk/wiki/How-to-create-a-new-release#create-release), which is a useful guide to a more complete process, and includes steps for adding manual release notes.

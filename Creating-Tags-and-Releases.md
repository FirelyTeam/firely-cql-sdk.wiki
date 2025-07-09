> [!IMPORTANT]  
> The versioning advice on this page is incorrect. Currently pre-releases are documented to be versioned as `1.0.5-alpha`, `1.0.6-alpha`. 
> <br>
> Instead it should be `2.1.0-alpha.18`. The documentation must be updated
> e.g.
> ```xml
> <PropertyGroup>
>   <VersionPrefix>2.1.0</VersionPrefix>
>   <VersionSuffix>alpha.18</VersionSuffix>
> </PropertyGroup>
> ```


To create a new Release, you have to first create a Tag. This page explains how to do this.

Note: For the CQL repo, there is no `Release Notes.md` in the repo yet. Instead, this can be added at the step where the Release is created mentioned later on this page.

## Before You Start
* Before you start, ensure all PR's are merged to the current development branch (`develop-2.0` at the time of writing this page)
* Capture the Firely .NET SDK version used in the VONK CQL Plugin. These need to be in sync. See property `FhirNetApiVersion` in [Vonk.props](https://github.com/FirelyTeam/Vonk/blob/develop/src/Vonk.props)
* You will need permissions to create Tags and Releases

## Update Version

To update the version in the .NET assemblies follow these steps.
Refer to this example PR [852](https://github.com/FirelyTeam/firely-cql-sdk/pull/852) which upgrades to `2.0.1-beta.0`. (Note that before this, the versioning was done incorrectly on the alpha releases)

1. Start by creating an issue on the backlog.

1. Check out the latest repo and create a branch

1. Open all the `*.props` files, and update the `VersionPrefix` and `VersionSuffix` properties e.g.

    ![image](https://github.com/user-attachments/assets/253220e9-ad01-40bb-acec-1235a5200445)

    **Semantic Versioning Guideline**:

    Update VersionPrefix:
    * MAJOR when you make incompatible API changes
    * MINOR when you add functionality in a backward compatible manner
    * PATCH when you make backward compatible bug fixes

    Update VersionSuffix: 
    NOTE: To number version suffix, you need to number then `beta.1`, `beta.2`, etc.
    * `alpha` is an exploratory phase and subject to changes without notice, usually for internal use during early testing.
    * `beta` is when features are locked down and features being developed, targeted for general public during external testing
    * `rc` (release candidate) is when features are completed and stable, for final testing before a official release
    * `<leave blank>` (official release) is when there are no major bugs left and reliable enough for public use 

1. Important - Keep the version in sync between the Firely SDK used and that in the VONK CQL Plugin. In the `.props` files, also update `FirelySdkVersion` if necessary. This needs to match `FhirNetApiVersion` in the VONK repo, [Vonk.props](https://github.com/FirelyTeam/Vonk/blob/develop/src/Vonk.props).

1. Commit the branch and pull and merge it. Important: You cannot deploy Releases from a Pull Request itself.

## Tagging 

The next step is to tag a commit with a version number. After completing the steps above, continue as follows:

1. Find the commit version that you want the new release on.

1. On your local environment open a command prompt in your folder containing the repo, then run these commands (replace the {tags}):

    1. Optional: To check the current list of tags in the repo 
    ```cmd
    git tag --list 
    ```
    1. Make sure you're on the main branch or your repo with the latest commit. Then capture the commit ID for the next step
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
After pushing the new tag from above, manually create a release for it:

1. In GitHub, go to [Tags](https://github.com/FirelyTeam/firely-cql-sdk/tags),  click `...` on the tag you're interested to release and click `Create Release`

1. Click the `Generate Release Notes` button, and add additional comments as necessary

1. For Pre-Release releases, tick the checkbox for `Pre-release`

1. Wait for [pipeline](https://dev.azure.com/firely/firely-net-sdk/_build?definitionId=143&_a=summary) to build

1. Click `Approve` on the last `Deploy packages to Nuget` step

1. A few minutes may pass before the Nuget package is visible.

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
  * [Hl7.Cql.CodeGeneration](https://www.nuget.org/packages/Hl7.Cql.CodeGeneration)
* Packaging
  * [Hl7.Cql.Packaging](https://www.nuget.org/packages/Hl7.Cql.Packaging)
* Invocation
  * [Hl7.Cql.Invocation](https://www.nuget.org/packages/Hl7.Cql.Invocation)

![image](https://github.com/user-attachments/assets/ed9a635f-1383-4fab-aabd-895091185ffa)

## References
* Creating Releases for [firely-net-sdk](https://github.com/FirelyTeam/firely-net-sdk/wiki/How-to-create-a-new-release#create-release), which is a useful guide to a more complete process, and includes steps for adding manual release notes.

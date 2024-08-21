To create a new Release, you have to first create a Tag. This page explains how to do this.

Note: For the CQL repo, there is no `Release Notes.md` in the repo yet. Instead, this can be added at the step where the Release is created mentioned later on this page.

## Before You Start
* Before you start, ensure all PR's are merged to the current development branch (`develop-2.0` at the time of writing this page)
* You will need permissions to create Tags and Releases
* Check that there are no version requirements above what is currently in Firely Server e.g. 
    * `Vonk.Server -> Vonk.Plugin.Cql -> Hl7.Cql.Packaging 2.0.1-alpha -> [Hl7.Cql.CodeGeneration.NET](http://hl7.cql.codegeneration.net/) 2.0.1-alpha -> Microsoft.CodeAnalysis.CSharp (>= 4.10.0)` Here `Hl7.Cql.CodeGeneration.NET` requires `Microsoft.CodeAnalysis.CSharp` >= 4.10.0, but Firely Server was still on 4.9.0 in this particular case!

## Update Version
To update the version in the .NET assemblies

1. Start by creating an issue on the backlog. Some previous examples: [463 - Update version to 2.0.1-alpha](https://github.com/FirelyTeam/firely-cql-sdk/issues/463)

1. Check out the latest repo and create a branch

1. Open all the `*.props` files, and update the `VersionPrefix` and `VersionSuffix` properties. See example PR: [467](https://github.com/FirelyTeam/firely-cql-sdk/pull/467/files)

    **Semantic Versioning Guideline**:

    Update VersionPrefix:
    * MAJOR when you make incompatible API changes
    * MINOR when you add functionality in a backward compatible manner
    * PATCH when you make backward compatible bug fixes

    Update VersionSuffix:
    * `alpha` is an exploratory phase and subject to changes without notice, usually for internal use during early testing
    * `beta` is when features are locked down and features being developed, targeted for general public during external testing
    * `rc` (release candidate) is when features are completed and stable, for final testing before a official release
    * `<leave blank>` (official release) is when there are no major bugs left and reliable enough for public use 

1. You have to rebuild the entire solution, which includes the demo projects. This will also update the `[System.CodeDom.Compiler.GeneratedCode(".NET Code Generation", "2.0.1.0")]` attribute version in the C# generated code. See example PR [472](https://github.com/FirelyTeam/firely-cql-sdk/pull/472/files).  (Do not use separate PR's for these steps, the two example PR's was by mistake)

1. Commit the branch and pull it.

## Tagging 
The next step is to tag a commit with a version number. After completing the steps above, continue as follows:

1. Find the commit version that you want the new release on.

1. On your local environment open a command prompt in your folder containing the repo, then run these commands (replace the {tags}):

    1. Optional: To check the current list of tags in the repo 
    ```cmd
    git tag --list 
    ```
    1. Create a new tag for a specific commit id, and with an optional message
    ```cmd
    git tag -a v2.0.1-alpha {commit-id}  -m "{message here}"
    ```
    1. Push the new tag to the remote repo. You will need permissions for this.
    ```cmd
    git push origin v2.0.1-alpha
    ```

## Releasing
After pushing the new tag from above, manually create a release for it:

1. In GitHub, go to [Tags](https://github.com/FirelyTeam/firely-cql-sdk/tags),  click `...` on the tag you're interested to release and click `Create Release`

1. Wait for [pipeline](https://dev.azure.com/firely/firely-net-sdk/_build?definitionId=143&_a=summary) to complete, note you may have to manually click `Approve` on the last `Deploy packages to Nuget` step

1. A few minutes may pass before the Nuget package is visible.

## References
* Creating Releases for [firely-net-sdk](https://github.com/FirelyTeam/firely-net-sdk/wiki/How-to-create-a-new-release#create-release), which is a useful guide to a more complete process, and includes steps for adding manual release notes.

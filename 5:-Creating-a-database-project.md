In reality, there are multiple ways you can create a database project. Most common ways to create one include:

1. Either extract performed or new database project created with a version of [Visual Studio](https://visualstudio.microsoft.com/?WT_mc_id=DP-MVP-5004032).
2. Either extract performed or new database project created with Azure Data Studio with the SQL Database Projects extension installed.
3. New project created by command line with the [Microsoft.Build.Sql](https://github.com/microsoft/DacFx/tree/main/src/Microsoft.Build.Sql/?WT.mc_id=DP-MVP-5004032) .NET SDK for [database projects](https://learn.microsoft.com/en-us/sql/ssdt/how-to-create-a-new-database-project?view=sql-server-ver16&WT.mc_id=DP-MVP-5004032).
4. New project created by command line with the [MSBuild.Sdk.SqlProj](https://github.com/rr-wfm/MSBuild.Sdk.SqlProj) (community driven offering).
5. Configuring [Microsoft Fabric Git integration](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration?WT.mc_id=DP-MVP-5004032) in a workspace containing a Data Warehouse.

I cover database projects in a blog post called ['Fabricators guide to database projects for Microsoft Fabric Data Warehouses'](https://www.kevinrchant.com/2024/10/22/fabricators-guide-to-database-projects-for-microsoft-fabric-data-warehouses/).
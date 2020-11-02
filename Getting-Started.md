This page will guide you through the first steps of setting up and using the Cha0s Data Tools Extension.
Working with Dynamics 365 (or CRM as previously referred to) Customization has always been quite an elaborate task. 

## Project Setup
**The first section is optional but recommended.**
Any project structure should be supported by the extension, but the following steps are some tips into a project structure that has worked well for a few years now.
To create a project structure that has some meaning start of sperating projects into component types rather than functional chunks.

```
ProjectName.sln
├──Core
|  ├──Core.csproj
|  ├──Helpers
|  |  └──StringHelper.cs
|  └──Managers
|     ├──AccountManager.cs
|     └──ContactManager.cs
├──Entities
|  ├──Entities.csproj
|  ├──Actions.cs
|  ├──Entities.cs
|  └──OptionSets.cs
├──Package
|  ├──Package.csproj
|  ├──Solution
|  |  ├──CRMSolutionUniquename
|  |     └──<exported files>
|  └──WebResources
|     └──new_
|        ├──Html
|        |  └──CustomWebresource.html
|        ├──Images
|        |  ├──Icons
|        |  |  └──CustomWebresourceIcon.svg
|        └──Script
|           └──CustomWebresource.js
├──Plugins
|  ├──Plugins.csproj
|  ├──Bases
|  |  └──PluginBase.cs
|  ├──Core
|  |  ├──Helpers
|  |  |  ├──(link)StringHelper.cs
|  |  └──Managers
|  |     ├──(link)AccountManager.cs
|  |     └──(link)ContactManager.cs
|  ├──Entities
|  |  ├──(link)Actions.cs
|  |  ├──(link)Entities.cs
|  |  └──(link)OptionSets.cs
|  ├──AccountPreOperationCreate.cs
|  └──ContactPostOperationUpdate.cs
└──Workflows
   ├──Workflows.csproj
   ├──Bases
   |  └──WorkflowActivityBase.cs
   ├──Core
   |  ├──Helpers
   |  |  └──(link)StringHelper.cs
   |  └──Managers
   |     ├──(link)AccountManager.cs
   |     └──(link)ContactManager.cs
   ├──Entities
   |  ├──(link)Actions.cs
   |  ├──(link)Entities.cs
   |  └──(link)OptionSets.cs
   └──SendEmailWorkflowActivity.cs
```

**Note the file with the prefix (link), plugins are required to be sandboxed when using 365 online, 3rd party assemblies references are not allowed. Do not reference the Core and Entities projects, reference the files as links.**

To explain the structure in short:
* **Core.csproj** contains all the business logic, broken down into managers by entity, any helpers and extension methods. AccountMananger containing something like AddDefaultAddressToAccount called from the PreOperationCreate plugin and helpers like CombineAddressInto1Line in StringHelper.cs
* **Entities.csproj** contains all your earlybound generated files
* **Package.csproj** contains your Solution specific files, exports, webresources, anything non assembly based.
* **Plugins.csproj** this one is pretty self explanitory, all the plugin code, used to build the plugins assembly to be added to the solution.
* **Workflows.csproj** technically this is optional (and most likely being depricated soon), but good to have seperate. All the custom workflow activites, same as plugins, if you do not include yours in the same assembly as plugins.

## Extension Setup
After installing the extension there are a few things that need to happen to have all the functionality working.

### Solutions
First thing to do is update the `cha0s2nd-vscode-cds.solution.folder` setting to the folder that should contain all the web resource in the Dynamics solution. This is relative to the workspace or root folder.
For above this will be `Package/Solution`.
The `cha0s2nd-vscode-cds.solution.folder` setting is optional since the file will be temporary, but the same applies as the export folder.

In order to obtain the dependancies required for solution import and export the following is required.
A project needs to have the [Microsoft.CrmSdk.CoreTools](https://www.nuget.org/packages/microsoft.crmsdk.coretools) nuget package installed. (The Package.csproj above is a good candidate).
Or you need to obtain the SolutionPackager.exe manually and keep the files somewhere in the solution structure.

### Web resouces
Same as Solutions the start is to update the `cha0s2nd-vscode-cds.webresources.folder` setting to the folder that should contain all the web resource in the Dynamics solution. This is relative to the workspace or root folder.
For above this will be `Package/WebResources`.

Every time a web resource is opened in the web resources folder the metadata (Display Name, Unique Name and Description) is auto populated and saved in the cds-webresource.json file kept in the automatically generated .vscode folder.
To populate all the metadata of all the files and ensure the project has the latest files currently in the system use the **Download and Map** command.
This retrieves all the files, writes them locally and updates the cds-webresource.json file.

### Spkl
Please refer to the [spkl setup guide](https://github.com/scottdurow/SparkleXrm/wiki/spkl) and videos to setup the project.
Once set up the only thing to do is enable the `cha0s2nd-vscode-cds.solution.folder` setting.
If you have an existing project migrating onto the extension, enable the `cha0s2nd-vscode-cds.spkl.useCachedConnections` setting to reuse the old connections.
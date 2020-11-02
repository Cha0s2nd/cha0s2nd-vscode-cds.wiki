This page will guide you through the first steps of setting up and using the Cha0s Data Tools Extension.
Working with Dynamics 365 (or CRM as previously referred to) Customization has always been quite an elaborate task. 

### Project Setup
**The first section is optional but recommended.**
Any project structure should be supported by the extension, but the following steps are some tips into a project structure that has worked well for a few years now.
To create a project structure that has some meaning start of sperating projects into component types rather than functional chunks.

```
ProjectName.sln
├──Core.csproj
|  └──Helpers
|  |  └──StringHelper.cs
|  └──Managers
|     ├──AccountManager.cs
|     └──ContactManager.cs
├──Entities.csproj
|  ├──Actions.cs
|  ├──Entities.cs
|  └──OptionSets.cs
├──Package.csproj
|  ├──Solution
|  |  ├──CRMSolutionUniquename
|  |  |  └──<exported files>
|  └──WebResources
|     ├──new_
|        ├──Html
|        |  └──CustomWebresource.html
|        ├──Images
|        |  ├──Icons
|        |  |  └──CustomWebresourceIcon.svg
|        └──Script
|           └──CustomWebresource.js
├──Plugins.csproj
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
└──Workflows.csproj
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

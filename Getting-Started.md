This page will guide you through the first steps of setting up and using the Cha0s Data Tools Extension.
Working with Dynamics 365 (or CRM as previously referred to) Customization has always been quite an elaborate task. 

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
|  ├──AccountPreOperationUpdate.cs
|  └──ContactPostOperationCreate.cs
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
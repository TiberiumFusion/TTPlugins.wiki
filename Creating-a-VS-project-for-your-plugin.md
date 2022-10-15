**←** Back to the [Developing with Visual Studio](https://github.com/TiberiumFusion/TTPlugins/wiki/Developing-with-Visual-Studio) overview article.

***

This section explains how to create a Visual Studio solution & project to compile your plugin and is intended for beginners. These steps are very basic, however, and can be translated to almost any .NET IDE.

***


## Creating a plugin project
These steps are shown with Visual Studio 2017, but you can use any IDE you like, as long as it can compile .NET projects.

If you do not have Visual Studio, you can download the Community edition from [the Visual Studio website](https://visualstudio.microsoft.com/). There are also various getting started materials on the Visual Studio website that are helpful for beginners.

◆ Open the New Project wizard (File -> New -> Project) and pick the Class Library (.NET Framework) template. Enter a name & location for your plugin project, and choose a CLR 4 release of the .NET Framework to target. It is recommended to [target .NET 4.5.2](https://www.microsoft.com/en-us/download/details.aspx?id=42637), which is the version that TTPlugins is compiled against and is either present or superseded on most users' PCs. Click OK to create the solution and project.

![Step 1 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step1.png)

◆ In the Solution Explorer, right click on the project References and add a reference to TTPlugins.dll. You can reference the version that's included in the Terraria Tweaker 2 install files, or you can download TTPlugins.dll and its XML code documentation file from the [Releases](https://github.com/TiberiumFusion/TTPlugins/releases) page (recommended).

![Step 2 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step2.png)

![Step 2b img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step2b.png)

![Step 2c img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step2c.png)

**◆ IMPORTANT:**
<br/>Depending on what types your plugin needs to be aware of, you will probably also need to add references to Terraria.exe itself and maybe some XNA assemblies. You can find Terraria.exe in your Terraria install folder, naturally. You can dig out the XNA assemblies from your computer's [GAC](https://docs.microsoft.com/en-us/dotnet/framework/app-domains/gac) or you can install the [XNA 4.0 Refresh SDK](https://www.microsoft.com/en-us/download/details.aspx?id=27599) and find the reference assemblies at `C:\Program Files (x86)\Microsoft XNA\XNA Game Studio\v4.0\References\Windows\x86`.

◆ Open the project properties and enter an assembly name and namespace for your project. If you are importing a plugin that you created in Terraria Tweaker 2, use the same name and namespace that's inside your plugin source code file(s).

![Step 3 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step3.png)

![Step 4 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step4.png)

◆ [Download the plugin class template from this repository](https://github.com/TiberiumFusion/TTPlugins/blob/master/Resources/PluginTemplate.cs). Open the default Class1.cs file and replace its contents with the contents of the PluginTemplate.cs. If you are importing a plugin that you already created in Terraria Tweaker 2, simply copy and paste the contents of your old plugin file instead of the contents of the template.

![Step 5 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step5.png)

![Step 6 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step6b.png)

◆ If you are using the template, fill out all of the `{{TEMPLATE}}` sections. Each section corresponds to a field in Terraria Tweaker 2's new plugin wizard. The `{{TEMPLATE_NAMESPACE}}` section should match the namespace you entered in the project Properties.

![Step 7 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step7.png)

◆ Rename the Class1.cs file to match the name of your plugin class.

![Step 8 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step8.png)

◆ You can now build the solution or project and Visual Studio will compile your plugin.

![Step 9 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step9.png)

◆ In the project's output folder, you will find your compiled plugin assembly, as well as TTPlugins and a bunch of XNA dependencies. You can ignore the XNA dependencies.

![Step 10 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step10.png)

◆ You can now copy your new plugin DLL file (and PDB if you are debugging) to your Plugins folder, then open Terraria Tweaker 2, edit a Tweak List, and enable your plugin.

![Step 11 img](http://www.tiberiumfusion.com/product/ttplugins/githubres/wiki/articles/precompiling/step11.png)

***

## Next
Read the [Embedding assets in your plugin](https://github.com/TiberiumFusion/TTPlugins/wiki/Embedding-resources-in-your-plugin) article to learn how to add images, sound, and other assets to your plugin as embedded resources.
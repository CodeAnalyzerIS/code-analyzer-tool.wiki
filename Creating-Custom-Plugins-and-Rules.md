# Custom Plugin Example

It is possible to extend the functionality of the analysis by creating your own plugins.  
In [this repository](https://github.com/CodeAnalyzerIS/custom-plugin-example) you can find an example of a custom Plugin which can be added to the Code Analyzer Tool.  

## How to create your own custom plugin?

To create your own custom plugin, you have add the following [nuget package](https://www.nuget.org/packages/CodeAnalyzerTool.API) to your project.  

This nuget package contains an API with an interface called `IPlugin` which should be implemented in your own custom Plugin `Class`.  
The interface contains only a single method, `Analyze` in which you will return the results of your analysis in the form of `Task<IEnumerable<AnalysisResult>>`.  

To enable and configure the plugin you must add the necessary information to the `plugins` list inside the config file. More information about configuration can be found [here](https://github.com/CodeAnalyzerIS/code-analyzer-tool/wiki/Configuration).

## How to use/install the custom plugin

The first important step is to edit the `.csproj` of the project to allow for the dependencies to be generated as `.dll`'s as well.  
This can be accomplished by doing the following:  
Add the following line inside the `PropertyGroup` element.  
```xml
<EnableDynamicLoading>true</EnableDynamicLoading>
```
The PropertyGroup could look something like this:  
```xml
<PropertyGroup>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <EnableDynamicLoading>true</EnableDynamicLoading>
</PropertyGroup>
```
If you don't want the project to create unnessecary dependencies (which are already implemented in the source code), 
you can check the source code dependencies and add the following line to the ones that are already available and you don't want to be generated again:  
```xml
<ExcludeAssets>runtime</ExcludeAssets>
```
Your package reference could look like this:  
```xml
<ItemGroup>
    <PackageReference Include="CodeAnalyzerTool.API" Version="0.0.2">
        <ExcludeAssets>runtime</ExcludeAssets>
    </PackageReference>
</ItemGroup>
```
  
After you have done these configurations, you can build the project but make sure the `.csproj` changes were saved.  

Once the files were generated, go to the directory where they were generated and copy them all.  
Then paste the files in the plugin folder which is specified by the configuration file (more information on that can be found [here](https://github.com/CodeAnalyzerIS/code-analyzer-tool/wiki/Configuration).

In this example plugin the configuration file specifies the directory as `*root*/CAT/readme/`. 

If you run the tool after doing these steps, the custom Plugin should automatically be loaded into and run by the tool.

# Custom Roslyn Rule Example

Custom rules can be written to extend the functionality of the built-in Roslyn plugin (which serves as the plugin that analyzes C# code). In [this repository](https://github.com/CodeAnalyzerIS/custom-roslyn-rule-example) you can find an example of a custom Roslyn Rule which can be added to the Code Analyzer Tool.  

## How to create your own custom rule?

To create your own custom rule, you have to install the following [nuget package](https://www.nuget.org/packages/CodeAnalyzerTool.RoslynPlugin.API) to your project.    

This nuget package contains an API with an abstract class called `RoslynRule` which should be inherited from in your custom rule class.  
The abstract `RoslynRule` class inherits from the `DiagnosticAnalyzer` abstract class that is created by the Roslyn API.  
We added 5 new properties to the `RoslynRule` class that need to be implemented to be compatible with our tool:
- RuleName
- Options
- Severity
- CodeExample (Optional)
- CodeExampleFix (Optional)

All these properties are added for the customization through the config file.  
The `RuleName` property indicates which `ruleName` should be used in the config file to configure and enable the rule.  

To initialise the `Options`, `Severity`, and `SupportedDiagnostic` properties, we suggest creating a default constructor which initialises these properties.  
Other than our custom properties, you can follow the `DiagnosticAnalyzer` guidelines.

![Roslyn Rule UML](https://raw.githubusercontent.com/CodeAnalyzerIS/code-analyzer-tool/main/Documentation/Diagrams/RoslynRule_UML.PNG)

## How to use/install the custom rule

The first important step is to edit the `.csproj` of the project to allow for the dependencies to be generated as `.dll`'s as well.  
This can be accomplished by doing the following:  
Add the following line to the `PropertyGroup`  
```xml
<EnableDynamicLoading>true</EnableDynamicLoading>
```
The `PropertyGroup` could look something like this:  
```xml
<PropertyGroup>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <EnableDynamicLoading>true</EnableDynamicLoading>
</PropertyGroup>
```
If you don't want the project to create unnessecary dependencies (which are already implemented in the source code), 
you can check the source code dependencies and add the following line to the ones that are already available and you don't want to be generated again:  
```xml
<ExcludeAssets>runtime</ExcludeAssets>
```
Your package reference could look like this:  
```xml
<PackageReference Include="CodeAnalyzerTool.RoslynPlugin.API" Version="0.0.5" >
    <ExcludeAssets>runtime</ExcludeAssets>
</PackageReference>
```
  
After you have done these configurations, you can build the project but make sure the `.csproj` changes were saved.  

Once the files were generated, go to the directory where they were generated and copy them all.  
Then paste the files in the plugin folder which is specified by the configuration file (more information on that can be found [here](https://github.com/CodeAnalyzerIS/code-analyzer-tool/wiki/Configuration)) but make sure to use the `rules` folder in the Roslyn plugin folder and then use the name specified in the rule as `RuleName` as foldername for the rule files.     
  

If you run the tool now, the custom rule should be implemented by the tool.
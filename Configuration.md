# Configuring the Code Analyzer Tool (CAT)
To configure the Code Analyzer tool, you have to add a config file called `CATConfig.json` to the root of your project.  
This config is written in Json and you can configure your code analyzer following the guidelines.  

When you run the tool, it will create a `CATSchema.json` file which are the guidelines that are to be followed when creating the config.  
The contents of the CATSchema can also be found at the bottom of this wiki page.

## Template
To get an empty template, you can copy the following:  
```json
{
  "projectName": "",
  "pluginsPath": "",
  "apiUrl": "",
  "repoUrl": "",
  "failSeverityThreshold": "",
  "plugins": []
}
```
Or you can execute the following command:
```bash
code-analyzer-tool --init
```

## Example
An example for an implemented config could be:  
```json
{
  "projectName": "Blazor-CRUD-webapp",
  "pluginsPath": "CAT/",
  "apiUrl": "code-analyzer-service.azurewebsites.net",
  "repoUrl": "https://github.com/Mmicko8/Blazor-CRUD-webapp",
  "failSeverityThreshold": "Error",
  "plugins": [
    {
      "pluginName": "Roslyn",
      "folderName": "Roslyn",
      "enabled": true,
      "rules": [
        {
          "ruleName": "RequireBracesInBlock",
          "enabled": true,
          "severity": "Info"
        },
        {
          "ruleName": "TestWithoutAssertion",
          "enabled": true,
          "severity": "Warning"
        },
        {
          "ruleName": "NamespaceContains",
          "enabled": true,
          "severity": "Info",
          "options": {
            "namespace": "com.infosupport"
          }
        },
        {
          "ruleName": "UnnecessaryTypeCast",
          "enabled": true,
          "severity": "Warning"
        },
        {
          "ruleName": "MakeLocalVariableConstant",
          "enabled": true,
          "severity": "Warning"
        }
      ]
    }
  ]
}
```

## CATSchema
This [schema](https://github.com/CodeAnalyzerIS/code-analyzer-tool/blob/main/CATSchema.json) can be imported in your json file to help you set up the config by adding autocomplete, and detecting missing required properties.

If you wish to have the schema locally, you can execute the following command:
```bash
code-analyzer-tool --generate-schema
```

## Configuration properties

### Global configuration properties

| Configuration property | Explanation |
|---------------------- | ----------- |
| apiUrl | URL of the domain of the set up Code Analyzer Service API.  |
| pluginsPath | Relative path (starting from the repository root) |
| plugins | List of PluginConfig's: Contains configuration for every (built-in OR external) plugin, see Plugin configuration properties below for more details. |

### Plugin configuration properties

| Configuration property | Explanation |
|---------------------- | ----------- |
| pluginName | Name of the Plugin. |
| folderName | Name of the directory where the plugin assemblies shall be stored. (Relative path starting from "pluginsPath" described above) |
| assemblyName (OPTIONAL)|  Name of the main .dll file of the Plugin (file extension INCLUDED). **This determines whether the plugin is external or built-in**, thus External plugins REQUIRE a AssemblyName and built-in pugins DISALLOW it. |
| enabled | On/ off switch for Plugin. true => ON, false => OFF |
| rules | List of RuleConfig's: Contains configuration for every rule of the Plugin, see Rule configuration properties below for more details. |


### Rule configuration properties

| Configuration property | Explanation |
|---------------------- | ----------- |
| ruleName | Name of the Rule. |
| enabled | On/ off switch for Rule. true => ON, false => OFF |
| severity | Severity of the rule, MUST be one of these values: "Info" or "Warning" or "Error". |
| options (OPTIONAL) | Dictionary where both key AND value must be of type 'String'. Contains extra config options that the specific rule can use during analysis. |
# Configuring the Code Analyzer Tool (CAT)
To configure the Code Analyzer tool, you have to add a config file called `CATConfig.json` to the root of your project.  
This config is written in Json and you can configure your code analyzer following the guidelines.  

When you run the tool, it will create a `CATSchema.json` file which are the guidelines that are to be followed when creating the config.  
The contents of the CATSchema can also be found at the bottom of this wiki page.

## Configuration properties

### Global configuration properties

| Configuration property | Explanation |
|---------------------- | ----------- |
| apiUrl | URL of the domain of the set up Code Analyzer Service API.  |
| pluginsPath | Relative path (starting from the repository root) |
| builtInPlugins | List of PluginConfig's: Contains configuration for every built-in plugin, see Plugin configuration properties below for more details. |
| plugins | List of PluginConfig's: Contains configuration for every (external/ custom) plugin, see Plugin configuration properties below for more details. |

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

## Template
To get an empty template, you can copy the following:  
```
{
   "apiUrl": "",
   "pluginsPath": "", (always relative to the root repository)
   "builtInPlugins" : [],
   "plugins": []
}
```
## Example
An example for an implemented config could be:  
```
{
   "apiUrl": "www.google.com",
   "pluginsPath": "CAT/",
   "plugins": [
    {
      "pluginName": "ReadMe",
      "folderName": "readme",
      "assemblyName": "ReadmePlugin.dll",
      "enabled": true,
      "rules": [
         {
           "ruleName": "ReadmeRule",
           "enabled": true,
           "severity": "Error"
         }
      ]
    },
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
          }
      ]
    }
    ]
}
```
## CATSchema
Make sure to follow this Json Schema to be able to run the analyzer:

```
{
  "definitions": {
    "PluginConfig": {
      "type": [
        "object",
        "null"
      ],
      "properties": {
        "pluginName": {
          "type": "string"
        },
        "assemblyName": {
          "type": [
            "string",
            "null"
          ]
        },
        "folderName": {
          "type": "string"
        },
        "enabled": {
          "type": "boolean"
        },
        "rules": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/RuleConfig"
          }
        }
      },
      "required": [
        "pluginName",
        "folderName",
        "enabled",
        "rules"
      ]
    },
    "RuleConfig": {
      "type": [
        "object",
        "null"
      ],
      "properties": {
        "ruleName": {
          "type": "string"
        },
        "enabled": {
          "type": "boolean"
        },
        "severity": {
          "type": "string",
          "enum": [
            "Info",
            "Warning",
            "Error"
          ]
        },
        "options": {
          "type": [
            "object",
            "null"
          ],
          "additionalProperties": {
            "type": [
              "string",
              "null"
            ]
          }
        }
      },
      "required": [
        "ruleName",
        "enabled",
        "severity",
        "options"
      ]
    }
  },
  "type": "object",
  "properties": {
    "apiUrl": {
      "type": "string"
    },
    "pluginsPath": {
      "type": "string"
    },
    "builtInPlugins": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/PluginConfig"
      }
    },
    "plugins": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/PluginConfig"
      }
    }
  },
  "required": [
    "apiUrl",
    "pluginsPath",
    "builtInPlugins",
    "plugins"
  ]
}
```
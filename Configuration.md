# Configuring the Code Analyzer Tool (CAT)
To configure the Code Analyzer tool, you have to add a config file called `CATConfig.json` to the root of your project.  
This config is written in Json and you can configure your code analyzer following the guidelines.  

To get an empty template, you can copy the following:  
```
{
   "apiUrl": "",
   "pluginsPath": "", (always relative to the root repository)
   "builtInPlugins" : [],
   "plugins": []
}
```

An example for an implemented config could be:  
```
{
   "apiUrl": "www.google.com",
   "pluginsPath": "CAT/",
   "builtInPlugins": [
    {
      "pluginName": "Roslyn",
      "folderName": "Roslyn",
      "enabled": true,
      "rules": [
	 {
           "ruleName": "BraceAnalyzer",
           "enabled": true,
           "severity": "Info",
           "options": {
	        "key1": "value1",
		"key2": "value2"
                (note that it's always "string": "string" even if it is a boolean, int, ...)
           }
         },
         {
           "ruleName": "NoAssertion",
           "enabled": true,
           "severity": "Error",
           "options": {
	        
           }
          },
	  {
           "ruleName": "NamespaceCheck",
           "enabled": true,
           "severity": "Error",
           "options": {
		"namespace": "com.infosupport"
           }
          }
      ]
    }
   ],
   "plugins": [
    {
      "pluginName": "ReadMe",
      "folderName": "readme",
      "assemblyName": "ReadmePlugin.dll",
      "enabled": false,
      "rules": [
         {
           "ruleName": "ReadmeRule",
           "enabled": true,
           "severity": "Info",
           "options": {
           }
         }
      ]
    }
    ]
}
```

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
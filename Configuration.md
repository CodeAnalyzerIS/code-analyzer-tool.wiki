# Configuring the Code Analyzer Tool (CAT)
To configure the Code Analyzer tool, you have to add a config file called CATConfig to the root of your project.  
This config is written in Json and you can configure your code analyzer following the guidelines.  

To get an empty template, you can copy the following:  
```
{
   "apiUrl": "",
   "pluginsPath": "", (always relative to the root repository)
   "plugins": []
}
```

An example for an implemented config could be:  
```
{
   "apiUrl": "www.google.com",
   "pluginsPath": "CAT/",
   "plugins": [
	{
      "pluginName": "Roslyn",
      "enabled": true,
      "rules": [
	 {
           "ruleName": "BraceAnalyzer",
           "enabled": true,
           "severity": info,
		   "options": {
			   "key1": "value1",
			   "key2": "value2"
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
        "rules": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/RuleConfig"
          }
        }
      },
      "required": [
        "pluginName",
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
    "plugins"
  ]
}
```
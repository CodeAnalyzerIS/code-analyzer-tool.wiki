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
      "rules": [
	 {
           "ruleName": "BraceAnalyzer",
           "enabled": true,
		   "options": {
			   "test": "value",
			   "test2": "value2"
         }
        }
      ]
    }
   ]
}
```
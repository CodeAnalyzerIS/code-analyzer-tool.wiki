## English
### Code Analyzer Tool (C.A.T.):
The main application that loads all plugins, executes them and bundles the results from them. These bundled results are then sent to the backend API of the Code Analyzer Service. The C.A.T. runs on the pipeline of each user's repositories.

### Code Analyzer Service (C.A.S.):
The C.A.S. contains a front and a backend, it processes analysis results provided by the C.A.T. and presents it on a web interface. Each user needs to host their own C.A.S. .

### Plugin:
Analysis program that analyzes the files, specified by the plugin itself, from the repository and from these the the results are processed and sent back to the CAT.

### Rule:
Part of a plugin that refers to a specific guideline or rule used to analyze code and detect any problems.  
OR  
Part of a plugin that checks off and reports whether or not specific conditions showing a problem are met.

---
## Nederlands

### Code Analyzer Tool (C.A.T.): 
De hoofdapplicatie dat alle plugins inlaadt, uitvoert en hiervan de resultaten bundelt. Deze gebundelde resultaten worden doorgestuurd naar de backend API van de Code Analyzer Service. De C.A.T. draait op de pipeline van de repositories van elke gebruiker.

### Code Analyzer Service (C.A.S.):
De C.A.S. bevat een front- en een backend, verwerkt de door de C.A.T. verstrekte analyseresultaten en presenteert deze op een webinterface. Elke gebruiker moet zijn eigen C.A.S. hosten.

### Plugin: 
Analyse programma dat de, door de plugin zelf gespecificeerde, bestanden van de repository analyseert en hiervan de de resultaten verwerkt en terugstuurt naar de CAT.

### Rule:
Deel van een plugin dat verwijst naar een specifieke richtlijn of voorschrift die wordt gebruikt om code te analyseren en eventuele problemen te detecteren.  
OF  
Deel van een plugin dat aftoetst of specifieke condities die een probleem aantonen wel of niet voldaan zijn en dit rapporteert.
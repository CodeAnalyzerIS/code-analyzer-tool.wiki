### Code Analyzer Tool (CAT): 
De hoofdapplicatie dat alle plugins inlaadt, uitvoert en hiervan de resultaten bundelt. Deze gebundelde resultaten worden doorgestuurd naar de backend API van de Code Analyzer Service.

### Plugin: 
Analyse programma dat de, door de plugin zelf gespecificeerde, bestanden van de repository analyseert en hiervan de de resultaten verwerkt en terugstuurt naar de CAT.

### Rule:
Deel van een plugin dat verwijst naar een specifieke richtlijn of voorschrift die wordt gebruikt om code te analyseren en eventuele problemen te detecteren.  
OF  
Deel van een plugin dat aftoetst of specifieke condities die een probleem aantonen wel of niet voldaan zijn en dit rapporteert.
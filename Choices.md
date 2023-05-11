# Why certain choices where made

TODO waarom runnen op pipeline ipv backend
## Trigger
Onderzoek naar alle triggers: Webhook, CI/CD pipeline, ...  
- Webhook niet mogelijk voor private repositories = deal breaker, want geen value voor Info Support.  
- CI/CD pipeline opzetten (in github = github actions)  
- Custom github action = gemakkelijker opzetten als eindgebruiker in github.  

## Hoe tool gebruiken na trigger?
### Lokaal runnen of op service runnen?
Gaan we tool lokaal runnen of op de service runnen?  
- Op service tool runnen  
    - Hoe te analyseren code daar krijgen?  
    - Terug clone probleem of zip sturen  
    - Grote zips niet goed  

- Lokaal runnen (zoals Sonarqube)  
    - Tool binnen halen en runnen in pipeline  
    - Data versturen naar service via API  

## Analyzer

### Gebruik maken van Roslyn

- Voordelen
    - Krachtige compiler
    - Ready-made API
        - Diagnostic, Syntax Kinds, ...
    - Gemakkelijk efficiënte analyse te doen m.b.v. initialize method van DiagnosticAnalyzers 
    - Veel inspiratie bronnen: bestaande Roslyn Analyzers
        - Mogelijkheid om deze in te bouwen als plugin
- Nadelen
    - Sterk gekoppeld aan C#/ Visual Basic
        - Architectuur kan zo gemaakt worden dat non-Roslyn analyse mogelijk is, maar dan is daar geen framework voor voorzien

## Plugin system
### NuGet
At first we thought we could use NuGet packages as a plugin system
- reason for idea:
    - Ready-made solution
    - We thought we could import existing Roslyn Analysers as NuGet packages and utilise them for analysis
- problemen:
    - You cannot load in plugins at runtime this way, adding plugins would mean changing source code
    - "Using existing NuGet package Roslyn Analysers to utilise for analysis" turns out it doesn't work that way: Nothing is exposed to call inside main application and calling them through reflection is possible but brings about its own problems
    - Version conflicts with existing Roslyn Analyzer Nuget packages

=> Conclusion: Not viable

## CAS inside main repo or separate?
=> inside main repo because we want to keep all the versions consistent among the projects.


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

### Make use of Roslyn

- pros
    - Powerfull compiler
    - Ready-made API
        - Diagnostic, Syntax Kinds, ...
    - Easy to do efficient analysis by utilising initialize method of DiagnosticAnalyzers 
    - Lots of sources of inspiration from existing Roslyn Analyzers
        - Possibility of easily incorporating these as plugins
- cons
    - strongly coupled to C#/ Visual Basic
        - Architecture can be made to allow for non-Roslyn analysis, but then there isn't a framework to make it plugin making easier.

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


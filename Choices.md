# Why certain choices where made

TODO waarom runnen op pipeline ipv backend

## Trigger
Resaarch of all possible triggers: Webhook, CI/CD pipeline, ...  
- Webhook not possible for private repositories = deal breaker, => no value for Info Support.  
- setup CI/CD pipeline (in github => use github actions)  
    - Custom github action => easier setup for github end-user.  

## Hoe tool gebruiken na trigger?
### Lokaal runnen of op service runnen?
Gaan we tool lokaal runnen of op de service runnen?  
- Run in deployed backend service  
    - How do we get the source code to analyze sent to the tool?  
        - either sending zips containing all of the code or using git clone (which doesn't work for private repos)  
        - zips would contain a lot of data and be possibly a hundred MB or more => not good

- Run locally in pipeline (like SonarQube)  
    - Download tool during CI/ CD and run it in the pipeline  
    - Transfer data to service through API call  

## Analyzer

### Make use of Roslyn

- pros
    - Powerful compiler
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


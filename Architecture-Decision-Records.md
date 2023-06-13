# ADR: Choosing where the Code Analyzer Tool executes

## Context

In the development of the Code Analyzer Tool, an important decision needed to be made regarding the execution environment for the tool. The C.A.T. can either be executed in a deployed backend (server/ cloud), or it could be run locally where it has direct access to the target source files. Both options offer distinct advantages and considerations that need to be evaluated.

### Option 1: Server/Cloud Execution

An advantage of this method is that it would make implementing the trigger quite easy, since you could use webhooks (e.g. Github Webhooks). Additionally, server/cloud execution provides scalability.  
A clear disadvantage is figuring out a way to access the entire target codebase. Because the C.A.T. requires all of the source files of the target repository to do its analysis you would need to somehow send over the entire codebase for each and every analysis, which would be terribly inefficiënt. Another drawback is that supporting private repositories would make it quite difficult as the C.A.T. wouldn't have access to the repository, and giving it access, while possible, seems like a bad idea considering security and user-friendliness.

### Option 2: Local/.NET Tool Execution

Running the Code Analyzer Tool as a local executable or a .NET tool provides convenience. The key advantage of this method is that the target codebase doesn't need to be transferred as it is available locally, thus can easily be accessed by the C.A.T. . It also allows developers to easily test it out as it can execute the directly on their local machines without the need to set anything up. Another advantage is the fact that it can technically be run offline; although, the analysis data would be lost this way as it can't be sent to the backend without an internet connection. The intended way to set up the C.A.T. with this option however, would be to integrate it into the CI/CD pipeline of your repositories.  
A disadvantage of doing it this way is that the execution time is strongly dependant on the processing power of the local environment.

## Decision Rational

We have chosen option 2 of running it locally as a .NET tool, because of the convenience it offers regarding accessing the target codebase. Having to transfer the entire target repository codebase each time an analysis is triggered is a complete deal-breaker as it we be a significant performance bottleneck. Supporting private repositories is also an essential requirement, which would be made difficult had we selected option 1. The ability to run the tool locally was also a nice bonus as this made the development cycle simpler, because we could sort out any by debugging the tool directly.

## Consequences
By choosing this option we acknowledge that the biggest chunk of processing will occur locally instead of on the deployed backend. A consequence of this is that the scalability of the application is reduced. This is not ideal; however, we think the advantages more than make up for this shortcoming. 







The Code Analyzer Tool

Run locally or deployed in the backend service?
Run in deployed backend service

How do we get the source code to analyze sent to the tool?
either sending zips containing all of the code or using git clone (which doesn't work for private repos)
zips would contain a lot of data and be possibly a hundred MB or more => not good
Run locally in pipeline (like SonarQube)

Download tool during CI/ CD and run it in the pipeline
Transfer data to service through API call



The Code Analyzer Tool requires a way to automatically trigger the analysis, because manually pushing a button every time you've made a change is tedious and not very user-friendly. We have identified two 


Research of all possible triggers: Webhook, CI/CD pipeline, ...  
- Webhook not possible for private repositories = deal breaker, => no value for Info Support.  
- setup CI/CD pipeline (in Github => use Github actions)  
    - Custom Github action => easier setup for Github end-user.  

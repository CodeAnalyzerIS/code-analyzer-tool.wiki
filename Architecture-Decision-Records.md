# ADR: Choosing where the Code Analyzer Tool executes

## Context

In the development of the Code Analyzer Tool, an important decision needed to be made regarding the execution environment for the tool. The C.A.T. can either be executed in a deployed backend (server/ cloud), or it could be run locally where it has direct access to the target source files. Both options offer distinct advantages and considerations that need to be evaluated.

### Option 1: Server/Cloud Execution

An advantage of this method is that it would make implementing the trigger quite easy, since you could use webhooks (e.g. Github Webhooks). Additionally, server/cloud execution provides scalability.  
A clear disadvantage is figuring out a way to access the entire target codebase. Because the C.A.T. requires all of the source files of the target repository to do its analysis you would need to somehow send over the entire codebase for each and every analysis, which would be terribly inefficiënt. Another drawback is that supporting private repositories would make it quite difficult as the C.A.T. wouldn't have access to the repository, and giving it access, while possible, seems like a bad idea considering security and user-friendliness.

### Option 2: Local/.NET Tool Execution

Running the Code Analyzer Tool as a local executable or a .NET tool provides convenience. The key advantage of this method is that the target codebase doesn't need to be transferred as it is available locally, thus can easily be accessed by the C.A.T. . It also allows developers to easily test it out as it can execute the directly on their local machines without the need to set anything up. Another advantage is the fact that it can technically be run offline; although, the analysis data would be lost this way as it can't be sent to the backend without an internet connection. The intended way to set up the C.A.T. with this option however, would be to integrate it into the CI/CD pipeline of your repositories.  
A disadvantage of doing it this way is that the execution time is strongly dependant on the processing power of the local environment.

## Decision Rationale

We have chosen option 2 of running it locally as a .NET tool, because of the convenience it offers regarding accessing the target codebase. Having to transfer the entire target repository codebase each time an analysis is triggered is a complete deal-breaker as it we be a significant performance bottleneck. Supporting private repositories is also an essential requirement, which would be made difficult had we selected option 1. The ability to run the tool locally was also a nice bonus as this made the development cycle simpler, because we could sort out any by debugging the tool directly.

## Consequences
By choosing this option we acknowledge that the biggest chunk of processing will occur locally instead of on the deployed backend. A consequence of this is that the scalability of the application is reduced. This is not ideal; however, we think the advantages more than make up for this shortcoming. 


# ADR: Choosing a trigger

## Context

The Code Analyzer Tool requires a way to automatically trigger the analysis, because manually pushing a button every time you've made a change is tedious and not very user-friendly. We have identified two user-friendly ways to do this: webhooks and the CI/CD Pipeline.

### Option 1: Webhooks

An advantage of this method is that setting up a webhook in for example Github is incredibly simple and quick. 
However, a clear disadvantage of making this choice is that it is only possible with the C.A.T. deployed on the backend service. It isn't very clear if it is even possible to use webhooks to send the target codebase over to the backend if the repository is private, which would be a major flaw.

### Option 2: CI/ CD

Using CI/ CD pipelines to trigger the C.A.T. is flexible since it isn't fully dependant on the choice of execution environment. This means that this option allows for both the C.A.T. deployed on the backend, as well as it being executed on the pipeline itself. This is a clear benefit since changing our choice mid-development for the execution environment would not make all the progress made for the trigger void.   
A reason not to pick CI/ CD over webhooks would be user-friendliness, setting up a pipeline isn't nearly as simple a webhook, especially for inexperienced developers. For Github user's specifically this might not be a big issue, since we could make a custom Github Action which would make setting up the pipeline a lot simpler.

## Decision Rationale

After careful consideration, we have decided to choose Option 2: CI/CD as the trigger for the Code Analyzer Tool. This option allows for the C.A.T. to be triggered regardless of the execution environment chosen. Furthermore, it ensures that progress made on the trigger is not invalidated if the execution environment choice changes during the development process. Most importantly though, as explained in the ADR: 'Choosing where the Code Analyzer Tool executes' we have chosen to use local execution for the C.A.T., thus making this option the only possible choice anyway.

## Consequences
By selecting CI/CD as the trigger for the C.A.T. , we acknowledge that it may deter potential users who are unfamiliar with CI/CD pipelines or are hesitant to adopt them. Setting up and configuring pipelines can be perceived as complex and may require a learning curve for those inexperienced with this technology. Consequently, some users who prefer a simpler and more straightforward setup may be less inclined to try the Code Analyzer Tool. However, we believe that selecting the CI/ CD pipeline as the trigger along with local execution of the C.A.T. allows us to make a higher quality product, thus earn us more potential users than the small reduction in user-friendliness will cost us.


# ADR: Single or separate Docker containers for frontend and backend deployment?

## Context

To allow for easy deployment we provide a Docker image for the Code Analyzer Service. The C.A.S. has a backend-, and a frontend component. The question is whether it's better to have separate containers for the backend and fronted or if they should be contained within a single container.

### Option 1: Separate containers

By separating the front end and back end into different containers, you can scale each component independently based on the demand. This modularity allows you to allocate resources efficiently, improving overall system performance and scalability. Another advantage is it provides a high level of isolation between the front end and back end. Each component runs in its own container with its dependencies, ensuring that issues in one component don't affect the other.
    
A clear disadvantage is that managing multiple containers adds complexity to the deployment and infrastructure management. You need to handle container orchestration, networking, etc. between the front end and back end containers.   
Another issue is that communication between the front end and back end also becomes more complex when they are separated into different containers. Another thing to worry about is keeping both the frontend and backend containers on compatible versions.

### Option 2: Single container
The main reason for using a single container is simplicity. The key advantage is keeping communication between the two containers simple, with a single container the frontend can be served as a static file by the backend since it is a Single Page Application. Another advantage is that the backend and frontend are always compatible with each other as they're always on the same version. However, you lose out on being able to scale the two independently. 


## Decision Rationale
After evaluating the advantages and disadvantages of both options, the decision is to use a single container for the Code Analyzer Service, containing both the frontend and backend components.

The main factor influencing this decision is simplicity. By having a single container, the communication between the frontend and backend remains straightforward. The frontend can be served as a static file by the backend since it is a Single Page Application, eliminating the need for complex networking and communication mechanisms between separate containers.

To improve the user-friendliness of our tool the use of a single container is also the better choice since the frontend and backend are always compatible with each other as they are on the same version.

While using separate containers would provide modularity, scalability, and isolation benefits, it would also introduce complexities in container orchestration, networking, and communication. These complexities are not worth the effort in our small-scale application.


## Consequences
We acknowledge that this decision to use a single container for the Code Analyzer Service has significant consequences, the main disadvantage being that you're able to scale the two independently. However, the advantages a single container offers through simplicity outweigh these disadvantages in our small-scale application.


# ADR: To use or not to use Roslyn Analyzers for making the C# plugin?

## Context
The C.A.T. uses a plugin system to do its analysis. Each plugin is responsible for a specific programming language. To create a plugin which will analyse C# code we are considering to use Roslyn. Roslyn is the C# compiler, it supports compilation with 'Diagnostic Analyzers'. These analyzers are similar to our own 'rule', and we could implement them in a way that's compatible our existing architecture. The question is it's better to write our own analyzers completely from scratch or to assimilate them with the already existing 'Roslyn Analyzers'.

### Pros
- Powerful compiler: Roslyn provides a robust and feature-rich compiler for C# code analysis, offering extensive capabilities for static analysis. It provides us with easy access to the syntax tree of each source file, a ready-made semantic model, etc.

- Ready-made API: Utilizing Roslyn Analyzers allows us to leverage an existing API specifically designed for code analysis as to not reinvent the wheel.

- Efficient: By utilizing the `initialization` method of Diagnostic Analyzers, we can easily perform efficient code analysis within our plugin. This is because `initialization` tells the compiler to run the analyzer only on the relevant part of the code, instead of letting it run on every single file, which would significantly hurt performance.

- Inspiration: Numerous available open-source Roslyn Analyzer packages can serve as valuable sources of inspiration and guidance for developing our own analysis rules and patterns.

- Existing Roslyn Analyzers: By supporting Roslyn Analyzers we could easily add a whole slew of existing open-source analyzers to our own project, expanding its functionality with almost no effort.

### Cons
Making our own framework for analysing a language over using Roslyn might be better, since other plugins which support different languages could then utilise this framework. Which would make creating plugins a whole lot more user-friendly. However, this would be quite a time-intensive and complex undertaking.

## Decision Rationale
We have chosen to make use of Roslyn Analyzers for developing the C# plugin, because of the reasons listed above, and also because we think that developing a custom framework for analysis would simply not be possible within the scope of this application/ internship.

## Consequences
Not making our own framework for analysis hurts the user-friendliness of creating your own plugin. As each plugin needs to implement its own way to create a syntax tree and semantic model to perform its static analysis. However, this option was simply not possible within the scope of our application/ internship.


# ADR: Keeping the Code Analyzer Service and Code Analyzer Tool in the Same Repository

## Context
Currently, the Code Analyzer Service and Code Analyzer Tool reside in separate repositories. The Code Analyzer Service provides the backend functionality, while the Code Analyzer Tool is responsible for the frontend. However, the question arises whether it is beneficial to keep both components in the same repository or continue with separate repositories.

### Option 1: Separate Repositories
An advantage of this method is that contributing to this open-source project might be easier when each of the major parts are split into separate repositories, since everything would be a lot more split up the Github issues/ pull requests/ branches would only pertain to that specific part. Syncing the versions of the C.A.T. and the C.A.S. with this approach would either be impossible or require some sort of very complicated CI/CD pipeline setup, so the best solution might be using separate versions. This has the advantage of only incrementing the version when a change is made within the specific part of the code (instead of increasing C.A.T. version whenever C.A.S. has an update). However, the main drawback is that compatibility between versions wouldn't be straightforward for the end-user, which is a big problem for user-friendliness.
  
A clear disadvantage of this approach is documentation Fragmentation: Having separate repositories for the C.A.S. and C.A.T. can lead to fragmented documentation. Users or contributors may need to switch between repositories, causing inconvenience and potentially impeding understanding and collaboration.

### Option 2: Single Repository
With a single repository, versioning becomes simpler. GitHub releases using the tag system can be utilised to manage and track versions, ensuring consistent and straightforward version control. By maintaining having synced versions of the Code Analyzer Service and Code Analyzer Tool, it becomes more user-friendly to ensure compatibility between the two.   
Another advantage is that keeping the Code Analyser Service and Code Analyzer Tool in the same repository centralises documentation. Users and contributors can access all relevant information in one place, reducing the need to navigate between multiple repositories. 

## Decision Rationale
After evaluating the advantages and considerations of both options, the decision is to switch over to a monorepo approach for the Code Analyzer Service and Code Analyzer Tool. The main reason being is that having the documentation all in one place, and a synced versioning is a huge user-friendliness benefit. Not being able to easily sync the versions is a deal-breaker, and that's why the polyrepo approach isn't an option.

## Consequences
We acknowledge that having a monorepo might scare off potential contributors since they're immediately faced with a large codebase with many different services contained within. If we had gone with a polyrepo approach this might've made contributing to this open-source project easier. However, we believe that the advantages of a monorepo approach outweigh this slight benefit that the polyrepo option offers.



![Image](https://raw.githubusercontent.com/CodeAnalyzerIS/code-analyzer-tool/main/Documentation/Diagrams/Architecture.png)

## Code Analyzer Tool (C.A.T.)
The main application that loads all plugins, executes them and bundles the results from them. These bundled results are then sent through a REST call to the backend API of the Code Analyzer Service. The C.A.T. runs on the pipeline of each user's repositories

### Plugin
A program that contains a group of rules pertaining to a specific target language. It bundles the results (rule violations) of all of its rules and passes it back to the C.A.T. . For example the (built-in) Roslyn plugin contains rules that analyse C# source code.

### Rule
Enforces a specific pattern/ style/ standard throughout the target codebase. Its algorithm analyses relevant parts of the target codebase to detect a specific code-smell, maintainability issue, formatting issue, etc. For example the `MakeLocalVariableConstantRule` of the Roslyn plugin alerts you if any local variables are found that could be made into constants.

## Code Analyzer Service (C.A.S.)
The Code Analyzer Service (C.A.S.) comprises both a frontend and a backend. It processes the analysis results provided by the C.A.T. and presents them through a web interface. Each user needs to host their own instance of the C.A.S., which can be done on a cloud platform like Microsoft Azure. The C.A.S. frontend and backend are packaged together in a single Docker image for convenient deployment.

## End-user repository
The repository of the user, which contains the target codebase, in other words it contains the code which gets analyzed by the Code Analyzer Tool. The C.A.T. is a .NET tool, this means that it can be run locally if downloaded through Nuget.org on your local machine. However, this also allows it to be run on a repository through the pipeline. Configuring the pipeline must be done by the users themselves; although, for Github specific users there's a custom Github Action to make this configuration easier.

## Config file
The user's repository also serves as the storage location for the configuration file of the C.A.T. The config file contains customizable data, including the severity level for each rule, additional options passed to the rules, the URL of the backend service API, and more. If stored in the root of the repository with the filename CATConfig.json, the C.A.T. is able to automatically read the config file. It is a JSON file that can be configured with a provided JSON schema, enabling autocomplete functionality in the user's integrated development environment (IDE) for ease of use.

### Backend service
The backend service of the C.A.S. provides an API for accessing and uploading analysis data. It receives analysis data from the C.A.T. through an API endpoint, where it processes and transforms the data by adding extra metadata and removing unnecessary information. The transformed data is then stored in a database, which must be configured by the user.

### Frontend service
The frontend service of the C.A.S. presents the analysis information in a structured manner through a web interface. It is built as a Single Page Application using React. The frontend retrieves the analysis data from the backend service through API calls. The frontend is served as a static file by the backend service.

## Deployment platform (e.g. Microsoft Azure)
The deployment of the C.A.S. is the responsibility of the user. Users have the flexibility to choose the deployment platform that suits their needs. The provided Docker container can be run on local machines, servers, or in a cloud environment like Microsoft Azure. The choice of platform depends on factors such as scalability, availability, and the user's infrastructure preferences.

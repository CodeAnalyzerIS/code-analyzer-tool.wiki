
![Image](https://github.com/alexanderwuytsIS/csharp_code_analyzer/blob/main/Documentation/Diagrams/Architecture.png)

## Code Analyzer Tool (C.A.T.)
The main application that loads all plugins, executes them and bundles the results from them. These bundled results are then sent through a REST call to the backend API of the Code Analyzer Service. The C.A.T. runs on the pipeline of each user's repositories

### Plugin
A program that contains a group of rules pertaining to a specific target language. It bundles the results (rule violations) of all of its rules and passes it back to the C.A.T. . For example the (built-in) Roslyn plugin contains rules that analyse C# source code.

### Rule
Enforces a specific pattern/ style/ standard throughout the target codebase. Its algorithm analyses relevant parts of the target codebase to detect a specific code-smell, maintainability issue, formatting issue, etc. For example the `MakeLocalVariableConstantRule` of the Roslyn plugin alerts you if any local variables are found that could be made into constants.

## Code Analyzer Service (C.A.S.)
The C.A.S. contains a front and a backend, it processes analysis results provided by the C.A.T. and presents it on a web interface. Each user needs to host their own C.A.S., for example on a cloud platform like Microsoft Azure. The backend and frontend are both available through a single Docker image containing both.

## End-user repository
The repository of the user, which contains the target codebase, in other words it contains the code which gets analyzed by the Code Analyzer Tool. The C.A.T. is a .NET tool, this means that it can be run locally if downloaded through Nuget.org on your local machine. However, this also allows it to be run on a repository through the pipeline. Configuring the pipeline must be done by the users themselves; although, for Github specific users there's a custom Github Action to make this configuration easier.

## Config file
The repository of the user is also the location where the configuration for the C.A.T. is stored. The config file contains configurable data such as: the severity of each rule, additional options that get passed over to the rule, the URL of the backend service API, et cetera. The C.A.T. automatically reads the config file if it is stored in the root of the repository with the filename set to `CATConfig.json`. The config file is a JSON file, which can be configured with the provided JSON schema to allow for autocomplete in the user's IDE for ease of use.

### Backend service
The backend service simply provides an API for accessing and uploading analysis data. So it receives Analysis data from the C.A.T. through an API endpoint, where it transforms the data, adding extra metadata and removing unnecessary information and stores it away. It stores all of this on a database, which has to be configured by the user.

### Frontend service
The frontend service displays the analysis information in a structured way using a web interface. The frontend uses a Single Page Application built with React. It acquires the data from the backend service through API calls. The frontend gets served as a static file by the backend service.

## Deployment platform (e.g. Microsoft Azure)
The C.A.S. needs to be deployed by the user themself. It is up to the user to choose which platform to use, the provided Docker container can be run on local machines, servers or in a cloud environment.

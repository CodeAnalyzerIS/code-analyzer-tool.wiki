
![Image](https://github.com/alexanderwuytsIS/csharp_code_analyzer/blob/main/Documentation/Diagrams/Architecture.png)

| Name | Definition |
| ---- | ---------- |
| Code Analyzer Tool (C.A.T.) | The main application that loads all plugins, executes them and bundles the results from them. These bundled results are then sent to the backend API of the Code Analyzer Service. The C.A.T. runs on the pipeline of each user's repositories |
| Code Analyzer Service (C.A.S.) | The C.A.S. contains a front and a backend, it processes analysis results provided by the C.A.T. and presents it on a web interface. Each user needs to host their own C.A.S. |
| Plugin | A program that contains a group of rules pertaining to a specific target language. It bundles the results (rule violations) of all of its rules and passes it back to the C.A.T. . For example the (built-in) Roslyn plugin contains rules that analyse C# source code. |
| Rule | Enforces a specific pattern/ style/ standard throughout the target codebase. Its algorithm analyses relevant parts of the target codebase to detect a specific code-smell, maintainability issue, formatting issue, etc. For example the `MakeLocalVariableConstantRule` of the Roslyn plugin alerts you if any local variables are found that could be made into constants. |
| Rule violations | The results of the analysis. A rule violation contains information regarding the piece of code that violated a specific rule. |
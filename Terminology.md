| Name | Definition |
| ---- | ---------- |
| Target codebase | All of the source files contained within the client's repository which get analyzed by the C.A.T. . |
| Code Analyzer Tool (C.A.T.) | The main application that loads all plugins, executes them and bundles the results from them. |
| Code Analyzer Service (C.A.S.) | The C.A.S. contains a front and a backend, it processes analysis results provided by the C.A.T. and presents it on a web interface. |
| Plugin | A program that contains a group of rules pertaining to a specific target language. For example the (built-in) Roslyn plugin contains rules that analyse C# source code. |
| Rule | Enforces a specific pattern/ style/ standard throughout the target codebase. Its algorithm analyses relevant parts of the target codebase to detect a specific code-smell, maintainability issue, formatting issue, etc. For example the `MakeLocalVariableConstantRule` of the Roslyn plugin alerts you if any local variables are found that could be made into constants. |
| Rule violations | The results of the analysis. A rule violation contains information regarding the piece of code that violated a specific rule. |
| NuGet | NuGet is a package manager for the .NET ecosystem that simplifies the process of managing and distributing software libraries, frameworks, and dependencies. It provides a centralized repository where developers can search for, download, and install reusable components, making it easier to incorporate third-party libraries into their .NET projects. This project makes use of NuGet to make allow for easy distribution of the Code Analyzer Tool.  |

For more information as to how the C.A.T., Plugins, C.A.S., etc. interact with eachother check out the [[Architecture]] wiki page.
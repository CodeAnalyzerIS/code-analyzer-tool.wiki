| Name | Definition |
| ---- | ---------- |
| Code Analyzer Tool (C.A.T.) | The main application that loads all plugins, executes them and bundles the results from them. These bundled results are then sent to the backend API of the Code Analyzer Service. The C.A.T. runs on the pipeline of each user's repositories |
| Code Analyzer Service (C.A.S.) | The C.A.S. contains a front and a backend, it processes analysis results provided by the C.A.T. and presents it on a web interface. Each user needs to host their own C.A.S. |
| Plugin | Analysis program that analyzes the files, specified by the plugin itself, from the repository and from these the the results are processed and sent back to the CAT |
| Rule | Part of a plugin that checks off and reports whether or not specific conditions showing a problem or codesmell are met. |
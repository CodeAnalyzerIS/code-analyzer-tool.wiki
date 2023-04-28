## SonarQube

https://www.sonarsource.com/  
https://sonarcloud.io/

---

## static analysis/ Roslyn

https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/  
https://www.youtube.com/watch?v=V4zqk4-LL1M  
https://www.youtube.com/watch?v=w9T8pSVcX3Q  
https://github.com/dotnet/roslyn/blob/main/docs/analyzers/Analyzer%20Actions%20Semantics.md
https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.csharp.syntaxkind?view=roslyn-dotnet-4.3.0  


https://stackoverflow.com/questions/40523510/sonarqube-with-custom-roslyn-based-rules  
https://github.com/SonarSource/sonarqube-roslyn-sdk  
https://github.com/semihokur/AsyncFixer  
https://github.com/Vannevelj/VSDiagnostics/blob/consoleapp/VSDiagnostics/VSDiagnostics.Console/Program.cs  

https://devblogs.microsoft.com/dotnet/how-to-write-a-roslyn-analyzer/  
https://learn.microsoft.com/en-us/visualstudio/code-quality/how-to-run-code-analysis-manually-for-managed-code?view=vs-2022  

---

## Plugin system
MEF? -> wss outdated  
https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support?source=recommendations  

---

## Dockerizing C# Project
https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows

---

## Executable
https://learn.microsoft.com/en-us/dotnet/core/tools/global-tools 

---

## Configuring Parameters for Roslyn Analyzers: 
https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#global-analyzerconfig

### Roslynator Example: LineIsTooLongAnalyzer

List of Analyzers: https://github.com/JosefPihrt/Roslynator/blob/main/docs/analyzers/README.md  
LineIsTooLongAnalyzer documentation: https://github.com/JosefPihrt/Roslynator/blob/main/docs/analyzers/RCS0056.md  
LineIsTooLongAnalyzer source code: https://github.com/JosefPihrt/Roslynator/blob/main/src/Formatting.Analyzers/CSharp/LineIsTooLongAnalyzer.cs  


Extensions for getting AnalyzerConfigOptions  
https://github.com/JosefPihrt/Roslynator/blob/56128e43a83749379e54e854a74451d5e6609422/src/Common/Extensions/CommonExtensions.cs#L130

The interesting part:  
```  
internal static AnalyzerConfigOptions GetConfigOptions(this SyntaxNodeAnalysisContext context) {`  
    return context.Options.AnalyzerConfigOptionsProvider.GetOptions(context.Node.SyntaxTree);`  
}
```    

``` 
internal static AnalyzerConfigOptions GetConfigOptions(this SyntaxTreeAnalysisContext context) {  
    return context.Options.AnalyzerConfigOptionsProvider.GetOptions(context.Tree);  
} 
```  

Config file template?: https://github.com/JosefPihrt/Roslynator/blob/main/src/Formatting.Analyzers/Formatting.Analyzers.Template.xml  
Config file?: https://github.com/JosefPihrt/Roslynator/blob/main/src/Formatting.Analyzers/Formatting.Analyzers.xml  


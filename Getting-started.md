# Getting started

## Installation
_Latest versions_  [![NuGet](https://img.shields.io/nuget/v/CodeAnalyzerTool.svg?label=nuget&color=blue&logo=nuget)](https://www.nuget.org/packages/CodeAnalyzerTool/)
[![dockerhub](https://img.shields.io/docker/v/alexanderwuytsis/code-analyzer-service.svg?label=dockerhub-image&color=blue&logo=docker)](https://hub.docker.com/repository/docker/alexanderwuytsis/code-analyzer-service/general)
[![Github Container Registry](https://img.shields.io/docker/v/alexanderwuytsis/code-analyzer-service.svg?label=github-image&color=blue&logo=docker)](https://github.com/CodeAnalyzerIS/code-analyzer-tool/pkgs/container/code-analyzer-service)

There are two ways to install the Code Analyzer Tool, depending on your requirements. Choose the method that best suits your needs:

1. **Integration with GitHub Actions**: If you want to incorporate the Code Analyzer Tool into your GitHub Actions workflows, you can use the [Code Analyzer Tool Action](https://github.com/marketplace/actions/code-analyzer-tool-action) available on the GitHub Marketplace. This method allows you to seamlessly integrate the tool into your CI/CD pipelines.

2. **Usage without Github Actions**: If you prefer to run the Code Analyzer Tool directly from the command line on your local development machine, you can install it as a dotnet tool from NuGet. This method enables you to analyze your code locally, providing insights and recommendations based on the configured rules.

Follow the instructions below for each installation method to get started with the Code Analyzer Tool. Choose the one that aligns with your desired usage.

<table>
<tr>
<th> Integration with Github Actions </th> <th> Usage without Github Actions </th>
</tr>
<tr>
<td> 

To integrate the Code Analyzer Tool into your GitHub Actions workflows, you can use the [Code Analyzer Tool Action](https://github.com/marketplace/actions/code-analyzer-tool-action) available on the GitHub Marketplace. 

</td>
<td>
Download the dotnet tool from NuGet by running the following command:

```bash
dotnet tool install --global CodeAnalyzerTool
```

This command will install the Code Analyzer Tool globally on your machine, making it accessible from any directory.
</td>
</tr>
<tr>
<td>

Example usage in a workflow:
```yaml
name: Analyse the code
on: [push]
        
jobs:
    run-code-analyzer-tool:
        runs-on: ubuntu-latest
        steps:
            - name: Checkout the code
              uses: actions/checkout@v3.5.2
            - name: Run Code Analyzer Tool
              uses: CodeAnalyzerIS/code-analyzer-tool-action@v2.0.0
```

</td>
<td>
Once the installation is complete, you can run the tool by executing the following command:

```bash
code-analyzer-tool
```

The tool will analyze the code in the current directory or the specified project directory, providing insights and recommendations based on the configured rules.
</td>
</tr>
<tr>
<td>
The Code Analyzer Tool Action will now be executed as part of your GitHub Actions workflow, providing code analysis insights and recommendations.
Utilizing the Code Analyzer Tool within your GitHub Actions workflows helps automate code analysis processes and ensure code quality throughout your development pipeline.
</td>
<td>
Using the Code Analyzer Tool locally through the command line gives you the flexibility to analyze your code whenever needed, making it convenient for individual developers and local code analysis workflows.

For alternative installation methods, refer to the [NuGet page](https://www.nuget.org/packages/CodeAnalyzerTool).

</td>
</tr>
</table>

### Integration with Github Actions
To integrate the Code Analyzer Tool into your GitHub Actions workflows, you can use the [Code Analyzer Tool Action](https://github.com/marketplace/actions/code-analyzer-tool-action) available on the GitHub Marketplace.

Example usage in a workflow:
```yaml
name: Analyse the code
on: [push]
        
jobs:
    run-code-analyzer-tool:
        runs-on: ubuntu-latest
        steps:
            - name: Checkout the code
              uses: actions/checkout@v3.5.2
            - name: Run Code Analyzer Tool
              uses: CodeAnalyzerIS/code-analyzer-tool-action@v2.0.0
```

### Local Usage
To install the Code Analyzer Tool locally, follow these steps:

Download the dotnet tool from NuGet by running the following command:

```bash
dotnet tool install --global CodeAnalyzerTool
```
For alternative installation methods, refer to the [NuGet page](https://www.nuget.org/packages/CodeAnalyzerTool).

### Code Analyzer Service
After running the tool, you can view the results in the terminal. Additionally, you can set up the Code Analyzer Service to access the results through a web interface.

To do this, you can follow these steps:
1. Pull the docker image from either the github container registry:
```bash
docker pull ghcr.io/codeanalyzeris/code-analyzer-service:0.0.27
```
Or from dockerhub:
```bash
docker pull alexanderwuytsis/code-analyzer-service:0.0.27
```

2. Deploy the Docker image according to your preferred deployment method. You can choose to run it locally, on a server, or on a cloud platform.  

3. Access the Code Analyzer Service web interface through the deployed URL or IP address.  

4. Explore the web interface to view the results of the code analysis performed by the tool.  

By following these steps, you can deploy and access the Code Analyzer Service to conveniently analyze and visualize your code quality results.

## Configuration
The Code Analyzer Tool requires a configuration file to specify the settings and rules for the analysis. To set up the configuration file, follow these steps:

1. Create a new file in the root of your code repository or project directory. You can either manually create a file called `CATConfig.json`, or use the following command to generate a template:
```bash
code-analyzer-tool --init
```
The command will provide you with a template and automatically implement the [CATSchema](https://github.com/CodeAnalyzerIS/code-analyzer-tool/blob/main/CATSchema.json), which helps with autocomplete during configuration creation.

2. Open the CATConfig.json file in your preferred IDE ([CATSchema](https://github.com/CodeAnalyzerIS/code-analyzer-tool/blob/main/CATSchema.json) can help you with autocomplete) or in a text editor.

3. Define the configuration settings based on your requirements. Here is an example configuration: 
```json
{
  "projectName": "Blazor-CRUD-webapp",
  "pluginsPath": "CAT/",
  "apiUrl": "code-analyzer-service.azurewebsites.net",
  "repoUrl": "https://github.com/Mmicko8/Blazor-CRUD-webapp",
  "failSeverityThreshold": "Error",
  "plugins": [
    {
      "pluginName": "Roslyn",
      "folderName": "Roslyn",
      "enabled": true,
      "rules": [
        {
          "ruleName": "RequireBracesInBlock",
          "enabled": true,
          "severity": "Info"
        },
        {
          "ruleName": "TestWithoutAssertion",
          "enabled": true,
          "severity": "Warning"
        },
        {
          "ruleName": "NamespaceContains",
          "enabled": true,
          "severity": "Info",
          "options": {
            "namespace": "com.infosupport"
          }
        },
        {
          "ruleName": "UnnecessaryTypeCast",
          "enabled": true,
          "severity": "Warning"
        },
        {
          "ruleName": "MakeLocalVariableConstant",
          "enabled": true,
          "severity": "Warning"
        }
      ]
    }
  ]
}
``` 
Customize the `projectName`, `pluginsPath`, `apiUrl`, `repoUrl`, `failSeverityThreshold`, and other properties according to your project's specifications.

4. Save the `CATConfig.json` file.

The configuration file allows you to customize the rules and settings used by the Code Analyzer Tool. Modify the configuration file as needed to suit your specific code analysis requirements.

Note: For detailed documentation on available configuration options and rule definitions, please refer to the [wiki](https://github.com/CodeAnalyzerIS/code-analyzer-tool/wiki/Configuration) page.

## Custom Plugins

If you're interested in creating custom plugins, you can refer to the [Custom Plugin Example repository](https://github.com/CodeAnalyzerIS/custom-plugin-example) for an example implementation and installation steps. This repository provides a guide and code samples to help you get started with creating your own plugins for the Code Analyzer Tool.

## Custom Roslyn Rule

To add custom Roslyn rules to the tool, check out the [Custom Roslyn Rule Example repository](https://github.com/CodeAnalyzerIS/custom-roslyn-rule-example) for an example rule that can be integrated with the built-in Roslyn Plugin. This repository demonstrates how to create a custom rule using the Roslyn analyzer framework and integrate it into the Code Analyzer Tool.
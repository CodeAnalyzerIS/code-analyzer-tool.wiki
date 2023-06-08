# Getting started

## Installation
To install the code analyzer tool, follow these steps:  
_Latest versions_  [![NuGet](https://img.shields.io/nuget/v/CodeAnalyzerTool.svg?label=nuget&color=blue&logo=nuget)](https://www.nuget.org/packages/CodeAnalyzerTool/)
[![dockerhub](https://img.shields.io/docker/v/alexanderwuytsis/code-analyzer-service.svg?label=docker&color=blue&logo=docker)](https://hub.docker.com/repository/docker/alexanderwuytsis/code-analyzer-service/general)
[![Github Container Registry](https://img.shields.io/docker/v/alexanderwuytsis/code-analyzer-service.svg?label=github-image&color=blue&logo=docker)](https://github.com/CodeAnalyzerIS/code-analyzer-tool/pkgs/container/code-analyzer-service)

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



## Usage

The most common usage will be running the tool in the pipeline in combination with a hosted Code Analyzer Service 
   
The tool requires a config file which should be placed in the root of the repository (or directory) that will be analysed  
Explanation to set-up the config file can be found in the wiki: https://github.com/CodeAnalyzerIS/code-analyzer-tool/wiki/Configuration

## Example for Custom plugins

In this repository you can find an example for a custom plugin and the installation steps:  
https://github.com/CodeAnalyzerIS/custom-plugin-example

## Example for Custom Roslyn rule

This repository contains an example for a custom rule that can be added to the Roslyn Plugin which is built-in in the tool:  
https://github.com/CodeAnalyzerIS/custom-roslyn-rule-example
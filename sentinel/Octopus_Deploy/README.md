# Octopus Deploy for Microsoft Sentinel

The Octopus Deploy solution for Microsoft Sentinel collects the audit events of an Octopus Deploy server (sign-ins, API keys, users, projects, variables, releases and deployments) through the Codeless Connector Framework (CCF).

> **Test build.** Not published, reviewed or supported by Microsoft. Try it in a test environment first.

| | |
|---|---|
| Install | [Deploy to Azure](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOctopus_Deploy%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOctopus_Deploy%2FcreateUiDefinition.json) |
| Content | 1 data connector, 1 parser(s), 4 analytic rule(s), 1 hunting query(ies) |
| Pull request | [Azure/Azure-Sentinel #16143](https://github.com/Azure/Azure-Sentinel/pull/16143) |
| Source | [Solutions/Octopus Deploy](https://github.com/zmour/azure-sentinel/tree/octopus-deploy-solution/Solutions/Octopus%20Deploy) |

[How to install](../README.md)

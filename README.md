# SIEM connectors

My integrations for four SIEM platforms, sorted by platform. **One integration = one folder = one pull request** in the official repository.

| Platform | Integrations | What you get | Official repository |
|---|---|---|---|
| [**Elastic**](elastic) | 111 | `.zip` package for Kibana | [elastic/integrations](https://github.com/elastic/integrations/pulls?q=is%3Apr+author%3Azmour) |
| [**Google SecOps**](google) | 68 | `.zip` response integration | [chronicle/content-hub](https://github.com/chronicle/content-hub/pulls?q=is%3Apr+author%3Azmour) |
| [**Microsoft Sentinel**](sentinel) | 55 | Solution with a Deploy button | [Azure/Azure-Sentinel](https://github.com/Azure/Azure-Sentinel/pulls?q=is%3Apr+author%3Azmour) |
| [**Splunk**](splunk) | 199 | One repository for each app or add-on | [My repositories](https://github.com/zmour?tab=repositories&q=splunk) |

> [!WARNING]
> The Elastic, Google SecOps and Microsoft Sentinel packages are **test builds**. They are not published, reviewed or supported by these companies. Most of them have been tested against a simulated API only, not a live account. Start in a test environment.

A package installed from here does not update by itself. Once an integration is in the official catalog, use the official version.

## Help and licenses

- Found a problem? Open an [issue](https://github.com/zmour/siem-connectors/issues) with the name of the connector and the error message. Remove tokens and personal data first.
- The packages keep the license of the repository for which they were written: Elastic License 2.0 (Elastic), MIT (Microsoft Sentinel) and Apache 2.0 (Google SecOps).
- Product names and logos belong to their owners. This project is not affiliated with them.
- The connectors were written with the help of an AI assistant (Claude).

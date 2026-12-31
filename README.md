# SIEM connectors: test builds for Elastic, Microsoft Sentinel and Google SecOps

Ready-to-install packages of the connectors that I have proposed to the three official repositories.

> [!WARNING]
> These are **test builds**. They are not published, reviewed or supported by Elastic, Microsoft or Google. Most of them have been tested against a simulated API only, not a live account. Start in a test environment.

| Platform | Connectors | Install |
|---|---|---|
| Elastic | 91 | [Guide](#elastic) |
| Microsoft Sentinel | 37 | [Guide](#microsoft-sentinel) |
| Google SecOps | 46 | [Guide](#google-secops) |

A package installed from here does not update by itself. Once a connector is in the official catalog, use the official version.

## Elastic

You need Kibana 8.19 or 9.1 and later, and a user that can install Fleet integrations.

1. Download the `.zip` of the connector from the table. Do not unzip it.
2. Send it to Kibana:

```bash
curl -X POST "https://<your-kibana>/api/fleet/epm/packages" \
  -u "<user>" \
  -H "kbn-xsrf: true" -H "Content-Type: application/zip" \
  --data-binary @figma-0.1.0.zip
```

3. In Kibana, open **Management > Integrations > Installed integrations**, choose the connector and add it to an agent policy.

| Connector | Download | Pull request |
|---|---|---|
| Airtable | [airtable-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/airtable-0.1.0.zip) | [#23503](https://github.com/elastic/integrations/pull/23503) |
| Alibaba Cloud ActionTrail | [alibaba_cloud-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/alibaba_cloud-0.1.0.zip) | [#23170](https://github.com/elastic/integrations/pull/23170) |
| Amazon DocumentDB | [aws_documentdb-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/aws_documentdb-0.1.0.zip) | [#23171](https://github.com/elastic/integrations/pull/23171) |
| Analyst1 | [analyst1-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/analyst1-0.1.0.zip) | [#23177](https://github.com/elastic/integrations/pull/23177) |
| Asana | [asana-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/asana-0.1.0.zip) | [#23501](https://github.com/elastic/integrations/pull/23501) |
| AttackIQ | [attackiq-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/attackiq-0.1.0.zip) | [#23178](https://github.com/elastic/integrations/pull/23178) |
| Authentic8 Silo | [authentic8_silo-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/authentic8_silo-0.1.0.zip) | [#23179](https://github.com/elastic/integrations/pull/23179) |
| Automox | [automox-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/automox-0.1.0.zip) | [#23180](https://github.com/elastic/integrations/pull/23180) |
| Azure DevOps | [azure_devops-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/azure_devops-0.1.0.zip) | [#23165](https://github.com/elastic/integrations/pull/23165) |
| Azure SQL Database Auditing | [azure_sql-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/azure_sql-0.1.0.zip) | [#23166](https://github.com/elastic/integrations/pull/23166) |
| Buildkite | [buildkite-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/buildkite-0.1.0.zip) | [#23346](https://github.com/elastic/integrations/pull/23346) |
| Calendly | [calendly-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/calendly-0.1.0.zip) | [#23506](https://github.com/elastic/integrations/pull/23506) |
| Carbon Black App Control | [carbon_black_app_control-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/carbon_black_app_control-0.1.0.zip) | [#23497](https://github.com/elastic/integrations/pull/23497) |
| Censys Attack Surface Management | [censys-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/censys-0.1.0.zip) | [#23344](https://github.com/elastic/integrations/pull/23344) |
| Checkmarx One | [checkmarx_one-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/checkmarx_one-0.1.0.zip) | [#23181](https://github.com/elastic/integrations/pull/23181) |
| CircleCI | [circleci-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/circleci-0.1.0.zip) | [#23182](https://github.com/elastic/integrations/pull/23182) |
| Cisco Catalyst Center | [cisco_catalyst_center-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/cisco_catalyst_center-0.1.0.zip) | [#23164](https://github.com/elastic/integrations/pull/23164) |
| Cisco Unified Communications Manager | [cisco_cucm-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/cisco_cucm-0.1.0.zip) | [#23467](https://github.com/elastic/integrations/pull/23467) |
| Cisco Webex Control Hub | [webex-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/webex-0.1.0.zip) | [#23196](https://github.com/elastic/integrations/pull/23196) |
| Cloudsmith | [cloudsmith-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/cloudsmith-0.1.0.zip) | [#23513](https://github.com/elastic/integrations/pull/23513) |
| Dell PowerProtect Data Manager | [dell_ppdm-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/dell_ppdm-0.1.0.zip) | [#23168](https://github.com/elastic/integrations/pull/23168) |
| Docker Hub | [docker_hub-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/docker_hub-0.1.0.zip) | [#23420](https://github.com/elastic/integrations/pull/23420) |
| Dolibarr | [dolibarr-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/dolibarr-0.1.0.zip) | [#23459](https://github.com/elastic/integrations/pull/23459) |
| Dropbox Business | [dropbox_business-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/dropbox_business-0.1.0.zip) | [#23453](https://github.com/elastic/integrations/pull/23453) |
| ERPNext | [erpnext-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/erpnext-0.1.0.zip) | [#23428](https://github.com/elastic/integrations/pull/23428) |
| Fastly | [fastly-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/fastly-0.1.0.zip) | [#23507](https://github.com/elastic/integrations/pull/23507) |
| Figma | [figma-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/figma-0.1.0.zip) | [#23499](https://github.com/elastic/integrations/pull/23499) |
| Filewall for Microsoft 365 | [filewall-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/filewall-0.1.0.zip) | [#23457](https://github.com/elastic/integrations/pull/23457) |
| Fortinet FortiAnalyzer | [fortinet_fortianalyzer-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/fortinet_fortianalyzer-0.1.0.zip) | [#23183](https://github.com/elastic/integrations/pull/23183) |
| FusionAuth | [fusionauth-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/fusionauth-0.1.0.zip) | [#23421](https://github.com/elastic/integrations/pull/23421) |
| GitGuardian | [gitguardian-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/gitguardian-0.1.0.zip) | [#23184](https://github.com/elastic/integrations/pull/23184) |
| Harness | [harness-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/harness-0.1.0.zip) | [#23514](https://github.com/elastic/integrations/pull/23514) |
| Have I Been Pwned | [haveibeenpwned-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/haveibeenpwned-0.1.0.zip) | [#23163](https://github.com/elastic/integrations/pull/23163) |
| HCP Terraform | [hcp_terraform-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/hcp_terraform-0.1.0.zip) | [#23502](https://github.com/elastic/integrations/pull/23502) |
| Hoxhunt | [hoxhunt-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/hoxhunt-0.1.0.zip) | [#23185](https://github.com/elastic/integrations/pull/23185) |
| Huntress | [huntress-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/huntress-0.1.0.zip) | [#23516](https://github.com/elastic/integrations/pull/23516) |
| Illumio Core | [illumio_core-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/illumio_core-0.1.0.zip) | [#23348](https://github.com/elastic/integrations/pull/23348) |
| Intercom | [intercom-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/intercom-0.1.0.zip) | [#23518](https://github.com/elastic/integrations/pull/23518) |
| Ivanti Device and Application Control | [ivanti_device_control-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/ivanti_device_control-0.1.0.zip) | [#23186](https://github.com/elastic/integrations/pull/23186) |
| JFrog Artifactory | [jfrog_artifactory-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/jfrog_artifactory-0.1.0.zip) | [#23159](https://github.com/elastic/integrations/pull/23159) |
| KnowBe4 | [knowbe4-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/knowbe4-0.1.0.zip) | [#23187](https://github.com/elastic/integrations/pull/23187) |
| KnowBe4 Defend | [knowbe4_defend-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/knowbe4_defend-0.1.0.zip) | [#23455](https://github.com/elastic/integrations/pull/23455) |
| Kong Konnect | [kong_konnect-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/kong_konnect-0.1.0.zip) | [#23345](https://github.com/elastic/integrations/pull/23345) |
| Lacework FortiCNAPP | [lacework-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/lacework-0.1.0.zip) | [#23347](https://github.com/elastic/integrations/pull/23347) |
| LaunchDarkly | [launchdarkly-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/launchdarkly-0.1.0.zip) | [#23419](https://github.com/elastic/integrations/pull/23419) |
| Linear | [linear-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/linear-0.1.0.zip) | [#23509](https://github.com/elastic/integrations/pull/23509) |
| MailRisk | [mailrisk-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/mailrisk-0.1.0.zip) | [#23456](https://github.com/elastic/integrations/pull/23456) |
| Make | [make-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/make-0.1.0.zip) | [#23511](https://github.com/elastic/integrations/pull/23511) |
| Material Security | [material_security-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/material_security-0.1.0.zip) | [#23188](https://github.com/elastic/integrations/pull/23188) |
| Metabase | [metabase-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/metabase-0.1.0.zip) | [#23464](https://github.com/elastic/integrations/pull/23464) |
| Microsoft Hyper-V | [hyperv-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/hyperv-0.1.0.zip) | [#23167](https://github.com/elastic/integrations/pull/23167) |
| MikroTik RouterOS | [mikrotik-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/mikrotik-0.1.0.zip) | [#23174](https://github.com/elastic/integrations/pull/23174) |
| Miro | [miro-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/miro-0.1.0.zip) | [#23517](https://github.com/elastic/integrations/pull/23517) |
| Mistral AI | [mistral_ai-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/mistral_ai-0.1.0.zip) | [#23422](https://github.com/elastic/integrations/pull/23422) |
| monday.com | [monday-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/monday-0.1.0.zip) | [#23505](https://github.com/elastic/integrations/pull/23505) |
| Neo4j | [neo4j-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/neo4j-0.1.0.zip) | [#23176](https://github.com/elastic/integrations/pull/23176) |
| NetBird | [netbird-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/netbird-0.1.0.zip) | [#23423](https://github.com/elastic/integrations/pull/23423) |
| Netwrix Privilege Secure | [netwrix_privilege_secure-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/netwrix_privilege_secure-0.1.0.zip) | [#23189](https://github.com/elastic/integrations/pull/23189) |
| Netwrix Threat Manager | [netwrix_threat_manager-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/netwrix_threat_manager-0.1.0.zip) | [#23190](https://github.com/elastic/integrations/pull/23190) |
| NinjaOne | [ninjaone-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/ninjaone-0.1.0.zip) | [#23191](https://github.com/elastic/integrations/pull/23191) |
| Nutanix Prism Central | [nutanix-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/nutanix-0.1.0.zip) | [#23175](https://github.com/elastic/integrations/pull/23175) |
| Odoo | [odoo-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/odoo-0.1.0.zip) | [#23458](https://github.com/elastic/integrations/pull/23458) |
| Omnissa Unified Access Gateway | [omnissa_uag-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/omnissa_uag-0.1.0.zip) | [#23468](https://github.com/elastic/integrations/pull/23468) |
| OneLogin | [onelogin-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/onelogin-0.1.0.zip) | [#23160](https://github.com/elastic/integrations/pull/23160) |
| OneSignal | [onesignal-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/onesignal-0.1.0.zip) | [#23508](https://github.com/elastic/integrations/pull/23508) |
| Oracle Cloud Infrastructure Audit | [oci-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/oci-0.1.0.zip) | [#23169](https://github.com/elastic/integrations/pull/23169) |
| Oracle Fusion Cloud Applications | [oracle_fusion-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/oracle_fusion-0.1.0.zip) | [#23463](https://github.com/elastic/integrations/pull/23463) |
| Oracle NetSuite | [netsuite-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/netsuite-0.1.0.zip) | [#23462](https://github.com/elastic/integrations/pull/23462) |
| PagerDuty | [pagerduty-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/pagerduty-0.1.0.zip) | [#23500](https://github.com/elastic/integrations/pull/23500) |
| Passbolt | [passbolt-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/passbolt-0.1.0.zip) | [#23425](https://github.com/elastic/integrations/pull/23425) |
| PlanetScale | [planetscale-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/planetscale-0.1.0.zip) | [#23512](https://github.com/elastic/integrations/pull/23512) |
| Postman | [postman-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/postman-0.1.0.zip) | [#23448](https://github.com/elastic/integrations/pull/23448) |
| Proxmox VE | [proxmox-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/proxmox-0.1.0.zip) | [#23173](https://github.com/elastic/integrations/pull/23173) |
| Pulumi Cloud | [pulumi_cloud-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/pulumi_cloud-0.1.0.zip) | [#23452](https://github.com/elastic/integrations/pull/23452) |
| Push Security | [push_security-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/push_security-0.1.0.zip) | [#23461](https://github.com/elastic/integrations/pull/23461) |
| Qualys TotalCloud CSPM | [qualys_totalcloud-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/qualys_totalcloud-0.1.0.zip) | [#23192](https://github.com/elastic/integrations/pull/23192) |
| RingCentral | [ringcentral-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/ringcentral-0.1.0.zip) | [#23424](https://github.com/elastic/integrations/pull/23424) |
| Salesforce Marketing Cloud | [salesforce_marketing_cloud-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/salesforce_marketing_cloud-0.1.0.zip) | [#23454](https://github.com/elastic/integrations/pull/23454) |
| SAP BTP | [sap_btp-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/sap_btp-0.1.0.zip) | [#23466](https://github.com/elastic/integrations/pull/23466) |
| Smartsheet | [smartsheet-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/smartsheet-0.1.0.zip) | [#23504](https://github.com/elastic/integrations/pull/23504) |
| StackHawk | [stackhawk-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/stackhawk-0.1.0.zip) | [#23515](https://github.com/elastic/integrations/pull/23515) |
| Stripe | [stripe-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/stripe-0.1.0.zip) | [#23449](https://github.com/elastic/integrations/pull/23449) |
| TeamViewer | [teamviewer-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/teamviewer-0.1.0.zip) | [#23158](https://github.com/elastic/integrations/pull/23158) |
| Thinkst Canary | [thinkst_canary-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/thinkst_canary-0.1.0.zip) | [#23162](https://github.com/elastic/integrations/pull/23162) |
| Twingate | [twingate-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/twingate-0.1.0.zip) | [#23193](https://github.com/elastic/integrations/pull/23193) |
| Ubiquiti UniFi | [unifi-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/unifi-0.1.0.zip) | [#23194](https://github.com/elastic/integrations/pull/23194) |
| Vanta | [vanta-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/vanta-0.1.0.zip) | [#23161](https://github.com/elastic/integrations/pull/23161) |
| VMware NSX Advanced Load Balancer (Avi) | [vmware_avi-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/vmware_avi-0.1.0.zip) | [#23195](https://github.com/elastic/integrations/pull/23195) |
| Webflow | [webflow-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/webflow-0.1.0.zip) | [#23510](https://github.com/elastic/integrations/pull/23510) |
| Weights & Biases | [weights_and_biases-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/weights_and_biases-0.1.0.zip) | [#23465](https://github.com/elastic/integrations/pull/23465) |
| Zendesk | [zendesk-0.1.0.zip](https://github.com/zmour/siem-connectors/raw/main/elastic/zendesk-0.1.0.zip) | [#23157](https://github.com/elastic/integrations/pull/23157) |

## Microsoft Sentinel

You need the **Microsoft Sentinel Contributor** role on the workspace.

1. Click **Deploy** in the table. The Azure portal opens with the solution loaded.
2. Choose the subscription, the resource group and the workspace of Microsoft Sentinel, then **Review + create**.
3. In Microsoft Sentinel, open **Data connectors**, find the connector and follow its page.

If the button does not open, search for **Deploy a custom template** in the Azure portal, choose **Build your own template in the editor**, and paste the content of `mainTemplate.json`.

| Solution | Install | Template | Pull request |
|---|---|---|---|
| Airtable | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FAirtable%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FAirtable%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Airtable/mainTemplate.json) | [#16120](https://github.com/Azure/Azure-Sentinel/pull/16120) |
| Asana | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FAsana%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FAsana%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Asana/mainTemplate.json) | [#16119](https://github.com/Azure/Azure-Sentinel/pull/16119) |
| Calendly | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCalendly%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCalendly%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Calendly/mainTemplate.json) | [#16116](https://github.com/Azure/Azure-Sentinel/pull/16116) |
| Canva | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCanva%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCanva%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Canva/mainTemplate.json) | [#16106](https://github.com/Azure/Azure-Sentinel/pull/16106) |
| Checkmarx One | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCheckmarx_One%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCheckmarx_One%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Checkmarx_One/mainTemplate.json) | [#16072](https://github.com/Azure/Azure-Sentinel/pull/16072) |
| Cisco Webex Control Hub | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCisco_Webex_Control_Hub%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCisco_Webex_Control_Hub%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Cisco_Webex_Control_Hub/mainTemplate.json) | [#16111](https://github.com/Azure/Azure-Sentinel/pull/16111) |
| Cursor | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCursor%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FCursor%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Cursor/mainTemplate.json) | [#16117](https://github.com/Azure/Azure-Sentinel/pull/16117) |
| Docker Hub | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FDocker_Hub%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FDocker_Hub%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Docker_Hub/mainTemplate.json) | [#16070](https://github.com/Azure/Azure-Sentinel/pull/16070) |
| Dolibarr | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FDolibarr%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FDolibarr%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Dolibarr/mainTemplate.json) | [#16096](https://github.com/Azure/Azure-Sentinel/pull/16096) |
| ERPNext | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FERPNext%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FERPNext%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/ERPNext/mainTemplate.json) | [#16076](https://github.com/Azure/Azure-Sentinel/pull/16076) |
| Fastly | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFastly%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFastly%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Fastly/mainTemplate.json) | [#16118](https://github.com/Azure/Azure-Sentinel/pull/16118) |
| Figma | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFigma%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFigma%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Figma/mainTemplate.json) | [#16113](https://github.com/Azure/Azure-Sentinel/pull/16113) |
| FusionAuth | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFusionAuth%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FFusionAuth%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/FusionAuth/mainTemplate.json) | [#16071](https://github.com/Azure/Azure-Sentinel/pull/16071) |
| HackerOne | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHackerOne%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHackerOne%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/HackerOne/mainTemplate.json) | [#16093](https://github.com/Azure/Azure-Sentinel/pull/16093) |
| HCP Terraform | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHCP_Terraform%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHCP_Terraform%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/HCP_Terraform/mainTemplate.json) | [#16115](https://github.com/Azure/Azure-Sentinel/pull/16115) |
| Hoxhunt | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHoxhunt%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FHoxhunt%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Hoxhunt/mainTemplate.json) | [#16109](https://github.com/Azure/Azure-Sentinel/pull/16109) |
| Iru | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FIru%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FIru%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Iru/mainTemplate.json) | [#16091](https://github.com/Azure/Azure-Sentinel/pull/16091) |
| Keycloak | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FKeycloak%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FKeycloak%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Keycloak/mainTemplate.json) | [#16077](https://github.com/Azure/Azure-Sentinel/pull/16077) |
| Kolide | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FKolide%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FKolide%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Kolide/mainTemplate.json) | [#16088](https://github.com/Azure/Azure-Sentinel/pull/16088) |
| LaunchDarkly | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FLaunchDarkly%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FLaunchDarkly%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/LaunchDarkly/mainTemplate.json) | [#16069](https://github.com/Azure/Azure-Sentinel/pull/16069) |
| Linear | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FLinear%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FLinear%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Linear/mainTemplate.json) | [#16121](https://github.com/Azure/Azure-Sentinel/pull/16121) |
| Make | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FMake%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FMake%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Make/mainTemplate.json) | [#16123](https://github.com/Azure/Azure-Sentinel/pull/16123) |
| Mistral AI Audit | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FMistral_AI_Audit%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FMistral_AI_Audit%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Mistral_AI_Audit/mainTemplate.json) | [#16073](https://github.com/Azure/Azure-Sentinel/pull/16073) |
| NinjaOne | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FNinjaOne%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FNinjaOne%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/NinjaOne/mainTemplate.json) | [#16110](https://github.com/Azure/Azure-Sentinel/pull/16110) |
| Odoo | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOdoo%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOdoo%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Odoo/mainTemplate.json) | [#16095](https://github.com/Azure/Azure-Sentinel/pull/16095) |
| OneSignal | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOneSignal%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOneSignal%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/OneSignal/mainTemplate.json) | [#16124](https://github.com/Azure/Azure-Sentinel/pull/16124) |
| Oracle Fusion Cloud Applications | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOracle_Fusion_Cloud_Applications%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FOracle_Fusion_Cloud_Applications%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Oracle_Fusion_Cloud_Applications/mainTemplate.json) | [#16097](https://github.com/Azure/Azure-Sentinel/pull/16097) |
| PagerDuty | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FPagerDuty%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FPagerDuty%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/PagerDuty/mainTemplate.json) | [#16114](https://github.com/Azure/Azure-Sentinel/pull/16114) |
| Postman | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FPostman%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FPostman%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Postman/mainTemplate.json) | [#16089](https://github.com/Azure/Azure-Sentinel/pull/16089) |
| RingCentral | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FRingCentral%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FRingCentral%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/RingCentral/mainTemplate.json) | [#16107](https://github.com/Azure/Azure-Sentinel/pull/16107) |
| Smartsheet | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FSmartsheet%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FSmartsheet%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Smartsheet/mainTemplate.json) | [#16125](https://github.com/Azure/Azure-Sentinel/pull/16125) |
| Stripe | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FStripe%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FStripe%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Stripe/mainTemplate.json) | [#16090](https://github.com/Azure/Azure-Sentinel/pull/16090) |
| TeamViewer | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTeamViewer%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTeamViewer%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/TeamViewer/mainTemplate.json) | [#16108](https://github.com/Azure/Azure-Sentinel/pull/16108) |
| Tines | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTines%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTines%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Tines/mainTemplate.json) | [#16126](https://github.com/Azure/Azure-Sentinel/pull/16126) |
| Twingate | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTwingate%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FTwingate%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Twingate/mainTemplate.json) | [#16112](https://github.com/Azure/Azure-Sentinel/pull/16112) |
| Webflow | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FWebflow%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FWebflow%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Webflow/mainTemplate.json) | [#16122](https://github.com/Azure/Azure-Sentinel/pull/16122) |
| Weights and Biases | [Deploy](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FWeights_and_Biases%2FmainTemplate.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fzmour%2Fsiem-connectors%2Fmain%2Fsentinel%2FWeights_and_Biases%2FcreateUiDefinition.json) | [mainTemplate.json](sentinel/Weights_and_Biases/mainTemplate.json) | [#16098](https://github.com/Azure/Azure-Sentinel/pull/16098) |

## Google SecOps

You need [uv](https://docs.astral.sh/uv/) and an API key of your Google SecOps SOAR instance.

1. Get the official repository and its `mp` tool:

```bash
git clone --depth 1 https://github.com/chronicle/content-hub.git
uv tool install mp --from git+https://github.com/chronicle/content-hub.git#subdirectory=packages/mp
mp config --root-path "$PWD/content-hub"
mp login --api-root https://<your-instance>.siemplify-soar.com --api-key <your-api-key>
```

2. Download the `.zip` of the integration from the table and unzip it in the community folder:

```bash
unzip figma.zip -d content-hub/content/response_integrations/third_party/community/
```

3. Send it to your instance. The name is the name of the folder:

```bash
mp push integration figma
```

4. In Google SecOps, open the integration, fill in its parameters and run **Ping**.

| Integration | Download | Pull request |
|---|---|---|
| 1Password | [one_password.zip](https://github.com/zmour/siem-connectors/raw/main/google/one_password.zip) | [#1663](https://github.com/chronicle/content-hub/pull/1663) |
| authentik | [authentik.zip](https://github.com/zmour/siem-connectors/raw/main/google/authentik.zip) | [#1611](https://github.com/chronicle/content-hub/pull/1611) |
| Blacklens | [blacklens.zip](https://github.com/zmour/siem-connectors/raw/main/google/blacklens.zip) | [#1626](https://github.com/chronicle/content-hub/pull/1626) |
| Buildkite | [buildkite.zip](https://github.com/zmour/siem-connectors/raw/main/google/buildkite.zip) | [#1612](https://github.com/chronicle/content-hub/pull/1612) |
| Calendly | [calendly.zip](https://github.com/zmour/siem-connectors/raw/main/google/calendly.zip) | [#1646](https://github.com/chronicle/content-hub/pull/1646) |
| Checkmarx One | [checkmarx_one.zip](https://github.com/zmour/siem-connectors/raw/main/google/checkmarx_one.zip) | [#1601](https://github.com/chronicle/content-hub/pull/1601) |
| Cursor | [cursor.zip](https://github.com/zmour/siem-connectors/raw/main/google/cursor.zip) | [#1648](https://github.com/chronicle/content-hub/pull/1648) |
| Dolibarr | [dolibarr.zip](https://github.com/zmour/siem-connectors/raw/main/google/dolibarr.zip) | [#1625](https://github.com/chronicle/content-hub/pull/1625) |
| Doppler | [doppler.zip](https://github.com/zmour/siem-connectors/raw/main/google/doppler.zip) | [#1609](https://github.com/chronicle/content-hub/pull/1609) |
| Dropbox Business | [dropbox_business.zip](https://github.com/zmour/siem-connectors/raw/main/google/dropbox_business.zip) | [#1620](https://github.com/chronicle/content-hub/pull/1620) |
| Entro Security | [entro.zip](https://github.com/zmour/siem-connectors/raw/main/google/entro.zip) | [#1628](https://github.com/chronicle/content-hub/pull/1628) |
| ERPNext | [erpnext.zip](https://github.com/zmour/siem-connectors/raw/main/google/erpnext.zip) | [#1610](https://github.com/chronicle/content-hub/pull/1610) |
| Fastly | [fastly.zip](https://github.com/zmour/siem-connectors/raw/main/google/fastly.zip) | [#1650](https://github.com/chronicle/content-hub/pull/1650) |
| Figma | [figma.zip](https://github.com/zmour/siem-connectors/raw/main/google/figma.zip) | [#1644](https://github.com/chronicle/content-hub/pull/1644) |
| Filewall for Microsoft 365 | [filewall.zip](https://github.com/zmour/siem-connectors/raw/main/google/filewall.zip) | [#1623](https://github.com/chronicle/content-hub/pull/1623) |
| FusionAuth | [fusionauth.zip](https://github.com/zmour/siem-connectors/raw/main/google/fusionauth.zip) | [#1600](https://github.com/chronicle/content-hub/pull/1600) |
| HackerOne | [hackerone.zip](https://github.com/zmour/siem-connectors/raw/main/google/hackerone.zip) | [#1660](https://github.com/chronicle/content-hub/pull/1660) |
| HCP Terraform | [hcp_terraform.zip](https://github.com/zmour/siem-connectors/raw/main/google/hcp_terraform.zip) | [#1645](https://github.com/chronicle/content-hub/pull/1645) |
| Hoxhunt | [hoxhunt.zip](https://github.com/zmour/siem-connectors/raw/main/google/hoxhunt.zip) | [#1658](https://github.com/chronicle/content-hub/pull/1658) |
| Iru | [iru.zip](https://github.com/zmour/siem-connectors/raw/main/google/iru.zip) | [#1616](https://github.com/chronicle/content-hub/pull/1616) |
| JumpCloud | [jumpcloud.zip](https://github.com/zmour/siem-connectors/raw/main/google/jumpcloud.zip) | [#1613](https://github.com/chronicle/content-hub/pull/1613) |
| KnowBe4 Defend | [knowbe4_defend.zip](https://github.com/zmour/siem-connectors/raw/main/google/knowbe4_defend.zip) | [#1621](https://github.com/chronicle/content-hub/pull/1621) |
| Kolide | [kolide.zip](https://github.com/zmour/siem-connectors/raw/main/google/kolide.zip) | [#1661](https://github.com/chronicle/content-hub/pull/1661) |
| LaunchDarkly | [launchdarkly.zip](https://github.com/zmour/siem-connectors/raw/main/google/launchdarkly.zip) | [#1599](https://github.com/chronicle/content-hub/pull/1599) |
| Linear | [linear.zip](https://github.com/zmour/siem-connectors/raw/main/google/linear.zip) | [#1652](https://github.com/chronicle/content-hub/pull/1652) |
| MailRisk | [mailrisk.zip](https://github.com/zmour/siem-connectors/raw/main/google/mailrisk.zip) | [#1622](https://github.com/chronicle/content-hub/pull/1622) |
| Make | [make.zip](https://github.com/zmour/siem-connectors/raw/main/google/make.zip) | [#1654](https://github.com/chronicle/content-hub/pull/1654) |
| Mistral AI | [mistral_ai.zip](https://github.com/zmour/siem-connectors/raw/main/google/mistral_ai.zip) | [#1602](https://github.com/chronicle/content-hub/pull/1602) |
| Monday | [monday.zip](https://github.com/zmour/siem-connectors/raw/main/google/monday.zip) | [#1655](https://github.com/chronicle/content-hub/pull/1655) |
| NetBird | [netbird.zip](https://github.com/zmour/siem-connectors/raw/main/google/netbird.zip) | [#1603](https://github.com/chronicle/content-hub/pull/1603) |
| Nextron THOR | [nextron_thor.zip](https://github.com/zmour/siem-connectors/raw/main/google/nextron_thor.zip) | [#1629](https://github.com/chronicle/content-hub/pull/1629) |
| NinjaOne | [ninja_one.zip](https://github.com/zmour/siem-connectors/raw/main/google/ninja_one.zip) | [#1659](https://github.com/chronicle/content-hub/pull/1659) |
| Odoo | [odoo.zip](https://github.com/zmour/siem-connectors/raw/main/google/odoo.zip) | [#1624](https://github.com/chronicle/content-hub/pull/1624) |
| OneSignal | [one_signal.zip](https://github.com/zmour/siem-connectors/raw/main/google/one_signal.zip) | [#1647](https://github.com/chronicle/content-hub/pull/1647) |
| OpenAI | [open_ai.zip](https://github.com/zmour/siem-connectors/raw/main/google/open_ai.zip) | [#1662](https://github.com/chronicle/content-hub/pull/1662) |
| Postman | [postman.zip](https://github.com/zmour/siem-connectors/raw/main/google/postman.zip) | [#1615](https://github.com/chronicle/content-hub/pull/1615) |
| Pulumi Cloud | [pulumi_cloud.zip](https://github.com/zmour/siem-connectors/raw/main/google/pulumi_cloud.zip) | [#1618](https://github.com/chronicle/content-hub/pull/1618) |
| RingCentral | [ringcentral.zip](https://github.com/zmour/siem-connectors/raw/main/google/ringcentral.zip) | [#1617](https://github.com/chronicle/content-hub/pull/1617) |
| Salesforce Marketing Cloud | [salesforce_marketing_cloud.zip](https://github.com/zmour/siem-connectors/raw/main/google/salesforce_marketing_cloud.zip) | [#1619](https://github.com/chronicle/content-hub/pull/1619) |
| Smartsheet | [smartsheet.zip](https://github.com/zmour/siem-connectors/raw/main/google/smartsheet.zip) | [#1651](https://github.com/chronicle/content-hub/pull/1651) |
| Snyk | [snyk.zip](https://github.com/zmour/siem-connectors/raw/main/google/snyk.zip) | [#1656](https://github.com/chronicle/content-hub/pull/1656) |
| Stripe | [stripe.zip](https://github.com/zmour/siem-connectors/raw/main/google/stripe.zip) | [#1614](https://github.com/chronicle/content-hub/pull/1614) |
| TeamViewer | [team_viewer.zip](https://github.com/zmour/siem-connectors/raw/main/google/team_viewer.zip) | [#1657](https://github.com/chronicle/content-hub/pull/1657) |
| Tines | [tines.zip](https://github.com/zmour/siem-connectors/raw/main/google/tines.zip) | [#1649](https://github.com/chronicle/content-hub/pull/1649) |
| Webflow | [webflow.zip](https://github.com/zmour/siem-connectors/raw/main/google/webflow.zip) | [#1653](https://github.com/chronicle/content-hub/pull/1653) |
| Weights and Biases | [weights_and_biases.zip](https://github.com/zmour/siem-connectors/raw/main/google/weights_and_biases.zip) | [#1627](https://github.com/chronicle/content-hub/pull/1627) |

## Help and licenses

- Found a problem? Open an [issue](https://github.com/zmour/siem-connectors/issues) with the name of the connector and the error message. Remove tokens and personal data first.
- The packages keep the license of the repository for which they were written: Elastic License 2.0 (Elastic), MIT (Microsoft Sentinel) and Apache 2.0 (Google SecOps).
- Product names and logos belong to their owners. This project is not affiliated with them.
- The connectors were written with the help of an AI assistant (Claude).

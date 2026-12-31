# Elastic

You need Kibana 9.4 or a later 9.x version, and a user that can install Fleet integrations.

1. Download the `.zip` of the connector from its folder. Do not unzip it.
2. Send it to Kibana:

```bash
curl -X POST "https://<your-kibana>/api/fleet/epm/packages" \
  -u "<user>" \
  -H "kbn-xsrf: true" -H "Content-Type: application/zip" \
  --data-binary @figma-0.1.0.zip
```

3. In Kibana, open **Management > Integrations > Installed integrations**, choose the connector and add it to an agent policy.

## 111 integrations

One folder and one pull request for each.

| Integration | What it does | Pull request |
|---|---|---|
| [Airtable](airtable) | Collect audit log events from Airtable with Elastic Agent. | [#23503](https://github.com/elastic/integrations/pull/23503) |
| [Alibaba Cloud ActionTrail](alibaba_cloud) | Collect Alibaba Cloud ActionTrail audit events from Simple Log Service (SLS) with Elastic Agent. | [#23170](https://github.com/elastic/integrations/pull/23170) |
| [Amazon DocumentDB](aws_documentdb) | Collect Amazon DocumentDB audit logs from CloudWatch Logs with Elastic Agent. | [#23171](https://github.com/elastic/integrations/pull/23171) |
| [Analyst1](analyst1) | Collect threat intelligence indicators tasked to an Analyst1 sensor with Elastic Agent. | [#23177](https://github.com/elastic/integrations/pull/23177) |
| [Asana](asana) | Collect audit log events from Asana with Elastic Agent. | [#23501](https://github.com/elastic/integrations/pull/23501) |
| [AttackIQ](attackiq) | Collect breach and attack simulation results from AttackIQ with Elastic Agent. | [#23178](https://github.com/elastic/integrations/pull/23178) |
| [Authentic8 Silo](authentic8_silo) | Collect Authentic8 Silo logs (sign-ins, browsing, downloads, uploads, admin audit) with Elastic Agent. | [#23179](https://github.com/elastic/integrations/pull/23179) |
| [Automox](automox) | Collect the Automox console audit trail (OCSF events) with Elastic Agent. | [#23180](https://github.com/elastic/integrations/pull/23180) |
| [Azure DevOps](azure_devops) | Collect the organization audit log from Azure DevOps Services with Elastic Agent. | [#23165](https://github.com/elastic/integrations/pull/23165) |
| [Azure SQL Database Auditing](azure_sql) | Collect Azure SQL Database and Managed Instance audit logs through Azure Event Hubs with Elastic Agent. | [#23166](https://github.com/elastic/integrations/pull/23166) |
| [BrowserStack](browserstack) | Collect audit logs from BrowserStack with Elastic Agent. | [#23543](https://github.com/elastic/integrations/pull/23543) |
| [Buildkite](buildkite) | Collect the Buildkite organization audit log with Elastic Agent. | [#23346](https://github.com/elastic/integrations/pull/23346) |
| [Calendly](calendly) | Collect activity log entries from Calendly with Elastic Agent. | [#23506](https://github.com/elastic/integrations/pull/23506) |
| [Carbon Black App Control](carbon_black_app_control) | Collect events from Carbon Black App Control with Elastic Agent. | [#23497](https://github.com/elastic/integrations/pull/23497) |
| [Censys Attack Surface Management](censys) | Collect risk events from Censys Attack Surface Management (ASM) with Elastic Agent. | [#23344](https://github.com/elastic/integrations/pull/23344) |
| [Checkmarx One](checkmarx_one) | Collect the Checkmarx One audit log (logins, API keys, result triage, configuration) with Elastic Agent. | [#23181](https://github.com/elastic/integrations/pull/23181) |
| [CircleCI](circleci) | Collect CircleCI organization audit logs streamed to Amazon S3 with Elastic Agent. | [#23182](https://github.com/elastic/integrations/pull/23182) |
| [Cisco Catalyst Center](cisco_catalyst_center) | Collect audit logs and assurance issues from Cisco Catalyst Center (formerly DNA Center) with Elastic Agent. | [#23164](https://github.com/elastic/integrations/pull/23164) |
| [Cisco Unified Communications Manager](cisco_cucm) | Collect call detail records from Cisco Unified Communications Manager with Elastic Agent. | [#23467](https://github.com/elastic/integrations/pull/23467) |
| [Cisco Webex Control Hub](webex) | Collect admin audit events and user sign-in/sign-out events from Cisco Webex Control Hub with Elastic Agent. | [#23196](https://github.com/elastic/integrations/pull/23196) |
| [ClickHouse Cloud](clickhouse_cloud) | Collect audit logs from ClickHouse Cloud with Elastic Agent. | [#23534](https://github.com/elastic/integrations/pull/23534) |
| [ClickUp](clickup) | Collect audit logs from ClickUp with Elastic Agent. | [#23531](https://github.com/elastic/integrations/pull/23531) |
| [Cloudsmith](cloudsmith) | Collect audit logs from Cloudsmith with Elastic Agent. | [#23513](https://github.com/elastic/integrations/pull/23513) |
| [CodeRabbit](coderabbit) | Collect audit logs from CodeRabbit with Elastic Agent. | [#23538](https://github.com/elastic/integrations/pull/23538) |
| [Customer.io](customerio) | Collect audit logs from Customer.io with Elastic Agent. | [#23542](https://github.com/elastic/integrations/pull/23542) |
| [Dell PowerProtect Data Manager](dell_ppdm) | Collect protection activities and alerts from Dell PowerProtect Data Manager with Elastic Agent. | [#23168](https://github.com/elastic/integrations/pull/23168) |
| [Docker Hub](docker_hub) | Collect organization audit logs from Docker Hub with Elastic Agent. | [#23420](https://github.com/elastic/integrations/pull/23420) |
| [Dolibarr](dolibarr) | Collect the history of changes from Dolibarr ERP/CRM with Elastic Agent. | [#23459](https://github.com/elastic/integrations/pull/23459) |
| [Drata](drata) | Collect audit logs from Drata with Elastic Agent. | [#23530](https://github.com/elastic/integrations/pull/23530) |
| [Dropbox Business](dropbox_business) | Collect team events from Dropbox Business with Elastic Agent. | [#23453](https://github.com/elastic/integrations/pull/23453) |
| [env0](env0) | Collect audit logs from env0 with Elastic Agent. | [#23528](https://github.com/elastic/integrations/pull/23528) |
| [ERPNext](erpnext) | Collect sign-ins, document changes and data exports from ERPNext and Frappe sites with Elastic Agent. | [#23428](https://github.com/elastic/integrations/pull/23428) |
| [Fastly](fastly) | Collect audit log events from Fastly with Elastic Agent. | [#23507](https://github.com/elastic/integrations/pull/23507) |
| [Figma](figma) | Collect activity logs from Figma with Elastic Agent. | [#23499](https://github.com/elastic/integrations/pull/23499) |
| [Filewall for Microsoft 365](filewall) | Collect email and file inspection logs from Filewall for Microsoft 365 with Elastic Agent. | [#23457](https://github.com/elastic/integrations/pull/23457) |
| [Fortinet FortiAnalyzer](fortinet_fortianalyzer) | Receive logs forwarded by FortiAnalyzer (FortiGate, FortiMail, FortiWeb, FortiProxy) over syslog with Elastic Agent. | [#23183](https://github.com/elastic/integrations/pull/23183) |
| [FusionAuth](fusionauth) | Collect login records and audit logs from FusionAuth with Elastic Agent. | [#23421](https://github.com/elastic/integrations/pull/23421) |
| [GitGuardian](gitguardian) | Collect audit logs and secret incidents from GitGuardian with Elastic Agent. | [#23184](https://github.com/elastic/integrations/pull/23184) |
| [Harness](harness) | Collect audit trail events from Harness with Elastic Agent. | [#23514](https://github.com/elastic/integrations/pull/23514) |
| [Have I Been Pwned](haveibeenpwned) | Collect breached accounts of your domains and the breach catalog from Have I Been Pwned with Elastic Agent. | [#23163](https://github.com/elastic/integrations/pull/23163) |
| [HCP Terraform](hcp_terraform) | Collect audit trails from HCP Terraform with Elastic Agent. | [#23502](https://github.com/elastic/integrations/pull/23502) |
| [Hoxhunt](hoxhunt) | Collect user-reported phishing incidents from Hoxhunt Respond with Elastic Agent. | [#23185](https://github.com/elastic/integrations/pull/23185) |
| [Huntress](huntress) | Collect incident reports from Huntress with Elastic Agent. | [#23516](https://github.com/elastic/integrations/pull/23516) |
| [Illumio Core](illumio_core) | Receive Illumio Core (PCE) audit events in JSON over syslog with Elastic Agent. | [#23348](https://github.com/elastic/integrations/pull/23348) |
| [Infisical](infisical) | Collect audit logs from Infisical with Elastic Agent. | [#23529](https://github.com/elastic/integrations/pull/23529) |
| [Intercom](intercom) | Collect teammate activity logs from Intercom with Elastic Agent. | [#23518](https://github.com/elastic/integrations/pull/23518) |
| [Ivanti Device and Application Control](ivanti_device_control) | Collect Ivanti Device and Application Control blocks, audits and device events from the Windows event log with Elastic Agent. | [#23186](https://github.com/elastic/integrations/pull/23186) |
| [JFrog Artifactory](jfrog_artifactory) | Collect request and router access logs from JFrog Artifactory with Elastic Agent. | [#23159](https://github.com/elastic/integrations/pull/23159) |
| [KnowBe4](knowbe4) | Collect phishing security test results and user risk scores from KnowBe4 with Elastic Agent. | [#23187](https://github.com/elastic/integrations/pull/23187) |
| [KnowBe4 Defend](knowbe4_defend) | Collect email threat events from KnowBe4 Defend (formerly Egress Defend) with Elastic Agent. | [#23455](https://github.com/elastic/integrations/pull/23455) |
| [Kong Konnect](kong_konnect) | Collect Kong Konnect organization audit logs (authentication, authorization and API access) with Elastic Agent. | [#23345](https://github.com/elastic/integrations/pull/23345) |
| [Lacework FortiCNAPP](lacework) | Collect alerts from Lacework FortiCNAPP (cloud, workload, container and identity threats) with Elastic Agent. | [#23347](https://github.com/elastic/integrations/pull/23347) |
| [LangSmith](langsmith) | Collect audit logs from LangSmith with Elastic Agent. | [#23535](https://github.com/elastic/integrations/pull/23535) |
| [LaunchDarkly](launchdarkly) | Collect audit log entries from LaunchDarkly with Elastic Agent. | [#23419](https://github.com/elastic/integrations/pull/23419) |
| [Lever](lever) | Collect audit logs from Lever with Elastic Agent. | [#23526](https://github.com/elastic/integrations/pull/23526) |
| [Linear](linear) | Collect audit log entries from Linear with Elastic Agent. | [#23509](https://github.com/elastic/integrations/pull/23509) |
| [Linode](linode) | Collect audit logs from Linode with Elastic Agent. | [#23544](https://github.com/elastic/integrations/pull/23544) |
| [MailRisk](mailrisk) | Collect reported email events and risk assessments from MailRisk by Secure Practice with Elastic Agent. | [#23456](https://github.com/elastic/integrations/pull/23456) |
| [Make](make) | Collect audit logs from Make with Elastic Agent. | [#23511](https://github.com/elastic/integrations/pull/23511) |
| [Material Security](material_security) | Receive Material Security issue (detection) changes and audit logs by webhook with Elastic Agent. | [#23188](https://github.com/elastic/integrations/pull/23188) |
| [Metabase](metabase) | Collect activity, view and query logs from self-hosted Metabase with Elastic Agent. | [#23464](https://github.com/elastic/integrations/pull/23464) |
| [Microsoft Hyper-V](hyperv) | Collect Hyper-V VM management and worker events from the Windows event log with Elastic Agent. | [#23167](https://github.com/elastic/integrations/pull/23167) |
| [MikroTik RouterOS](mikrotik) | Collect syslog from MikroTik RouterOS devices (firewall, logins, DHCP, configuration changes) with Elastic Agent. | [#23174](https://github.com/elastic/integrations/pull/23174) |
| [Miro](miro) | Collect audit logs from Miro with Elastic Agent. | [#23517](https://github.com/elastic/integrations/pull/23517) |
| [Mistral AI](mistral_ai) | Collect organization audit logs from Mistral AI with Elastic Agent. | [#23422](https://github.com/elastic/integrations/pull/23422) |
| [monday.com](monday) | Collect audit logs from monday.com with Elastic Agent. | [#23505](https://github.com/elastic/integrations/pull/23505) |
| [Neo4j](neo4j) | Collect security and query logs from Neo4j with Elastic Agent. | [#23176](https://github.com/elastic/integrations/pull/23176) |
| [NetBird](netbird) | Collect audit events and network traffic events from NetBird with Elastic Agent. | [#23423](https://github.com/elastic/integrations/pull/23423) |
| [Netwrix Privilege Secure](netwrix_privilege_secure) | Receive Netwrix Privilege Secure (PAM) activity sessions, logins and credential events (CEF over syslog) with Elastic Agent. | [#23189](https://github.com/elastic/integrations/pull/23189) |
| [Netwrix Threat Manager](netwrix_threat_manager) | Receive Netwrix Threat Manager threat detections (CEF over syslog) with Elastic Agent. | [#23190](https://github.com/elastic/integrations/pull/23190) |
| [New Relic](new_relic) | Collect audit logs from New Relic with Elastic Agent. | [#23533](https://github.com/elastic/integrations/pull/23533) |
| [NinjaOne](ninjaone) | Collect activities (alerts, remote actions, logins, script runs) from NinjaOne RMM with Elastic Agent. | [#23191](https://github.com/elastic/integrations/pull/23191) |
| [Nutanix Prism Central](nutanix) | Collect alerts and audit events from Nutanix Prism Central with Elastic Agent. | [#23175](https://github.com/elastic/integrations/pull/23175) |
| [Octopus Deploy](octopus_deploy) | Collect audit logs from Octopus Deploy with Elastic Agent. | [#23537](https://github.com/elastic/integrations/pull/23537) |
| [Odoo](odoo) | Collect user sessions and record changes from Odoo with Elastic Agent. | [#23458](https://github.com/elastic/integrations/pull/23458) |
| [Omnissa Unified Access Gateway](omnissa_uag) | Receive the logs of Omnissa (formerly VMware) Unified Access Gateway over syslog with Elastic Agent. | [#23468](https://github.com/elastic/integrations/pull/23468) |
| [OneLogin](onelogin) | Collect events from OneLogin with Elastic Agent. | [#23160](https://github.com/elastic/integrations/pull/23160) |
| [OneSignal](onesignal) | Collect audit logs from OneSignal with Elastic Agent. | [#23508](https://github.com/elastic/integrations/pull/23508) |
| [OpenVPN CloudConnexa](cloudconnexa) | Collect audit logs from OpenVPN CloudConnexa with Elastic Agent. | [#23536](https://github.com/elastic/integrations/pull/23536) |
| [Oracle Cloud Infrastructure Audit](oci) | Collect Oracle Cloud Infrastructure (OCI) audit logs through OCI Streaming with Elastic Agent. | [#23169](https://github.com/elastic/integrations/pull/23169) |
| [Oracle Fusion Cloud Applications](oracle_fusion) | Collect the audit history from Oracle Fusion Cloud Applications with Elastic Agent. | [#23463](https://github.com/elastic/integrations/pull/23463) |
| [Oracle NetSuite](netsuite) | Collect sign-ins and record changes from Oracle NetSuite with Elastic Agent. | [#23462](https://github.com/elastic/integrations/pull/23462) |
| [PagerDuty](pagerduty) | Collect audit records from PagerDuty with Elastic Agent. | [#23500](https://github.com/elastic/integrations/pull/23500) |
| [Passbolt](passbolt) | Collect action logs from Passbolt with Elastic Agent. | [#23425](https://github.com/elastic/integrations/pull/23425) |
| [PlanetScale](planetscale) | Collect organization audit logs from PlanetScale with Elastic Agent. | [#23512](https://github.com/elastic/integrations/pull/23512) |
| [Postman](postman) | Collect audit logs from Postman with Elastic Agent. | [#23448](https://github.com/elastic/integrations/pull/23448) |
| [Proxmox VE](proxmox) | Collect cluster tasks and the cluster log from Proxmox Virtual Environment with Elastic Agent. | [#23173](https://github.com/elastic/integrations/pull/23173) |
| [Pulumi Cloud](pulumi_cloud) | Collect organization audit logs from Pulumi Cloud with Elastic Agent. | [#23452](https://github.com/elastic/integrations/pull/23452) |
| [Push Security](push_security) | Receive browser detections, controls, activity and audit events from Push Security by webhook with Elastic Agent. | [#23461](https://github.com/elastic/integrations/pull/23461) |
| [Pydantic Logfire](logfire) | Collect audit logs from Pydantic Logfire with Elastic Agent. | [#23540](https://github.com/elastic/integrations/pull/23540) |
| [Qualys TotalCloud CSPM](qualys_totalcloud) | Collect cloud posture control evaluations (CSPM) for AWS, Azure and GCP from Qualys TotalCloud with Elastic Agent. | [#23192](https://github.com/elastic/integrations/pull/23192) |
| [Render](render) | Collect audit logs from Render with Elastic Agent. | [#23525](https://github.com/elastic/integrations/pull/23525) |
| [RingCentral](ringcentral) | Collect the account audit trail from RingCentral with Elastic Agent. | [#23424](https://github.com/elastic/integrations/pull/23424) |
| [Rootly](rootly) | Collect audit logs from Rootly with Elastic Agent. | [#23532](https://github.com/elastic/integrations/pull/23532) |
| [Salesforce Marketing Cloud](salesforce_marketing_cloud) | Collect Audit Trail events from Salesforce Marketing Cloud Engagement with Elastic Agent. | [#23454](https://github.com/elastic/integrations/pull/23454) |
| [SAP BTP](sap_btp) | Collect audit logs from SAP Business Technology Platform subaccounts with Elastic Agent. | [#23466](https://github.com/elastic/integrations/pull/23466) |
| [Scaleway](scaleway) | Collect audit logs from Scaleway with Elastic Agent. | [#23527](https://github.com/elastic/integrations/pull/23527) |
| [Smartsheet](smartsheet) | Collect events from Smartsheet with Elastic Agent. | [#23504](https://github.com/elastic/integrations/pull/23504) |
| [StackHawk](stackhawk) | Collect audit logs from StackHawk with Elastic Agent. | [#23515](https://github.com/elastic/integrations/pull/23515) |
| [Statsig](statsig) | Collect audit logs from Statsig with Elastic Agent. | [#23539](https://github.com/elastic/integrations/pull/23539) |
| [Stripe](stripe) | Collect events from Stripe with Elastic Agent. | [#23449](https://github.com/elastic/integrations/pull/23449) |
| [TeamViewer](teamviewer) | Collect audit events and connection reports from TeamViewer with Elastic Agent. | [#23158](https://github.com/elastic/integrations/pull/23158) |
| [Thinkst Canary](thinkst_canary) | Collect incidents from Thinkst Canary honeypots and Canarytokens with Elastic Agent. | [#23162](https://github.com/elastic/integrations/pull/23162) |
| [Twingate](twingate) | Collect Twingate network access events, audit logs and DNS filtering logs synced to Amazon S3 with Elastic Agent. | [#23193](https://github.com/elastic/integrations/pull/23193) |
| [Ubiquiti UniFi](unifi) | Receive UniFi Network SIEM events (CEF) and UniFi gateway firewall logs over syslog with Elastic Agent. | [#23194](https://github.com/elastic/integrations/pull/23194) |
| [Vanta](vanta) | Collect compliance test results and vulnerabilities from Vanta with Elastic Agent. | [#23161](https://github.com/elastic/integrations/pull/23161) |
| [VMware NSX Advanced Load Balancer (Avi)](vmware_avi) | Receive NSX Advanced Load Balancer (Avi) application/WAF logs and controller events over syslog with Elastic Agent. | [#23195](https://github.com/elastic/integrations/pull/23195) |
| [Webflow](webflow) | Collect workspace audit logs from Webflow with Elastic Agent. | [#23510](https://github.com/elastic/integrations/pull/23510) |
| [Weights & Biases](weights_and_biases) | Collect audit logs from Weights & Biases with Elastic Agent. | [#23465](https://github.com/elastic/integrations/pull/23465) |
| [WorkOS](workos) | Collect audit logs from WorkOS with Elastic Agent. | [#23541](https://github.com/elastic/integrations/pull/23541) |
| [Zendesk](zendesk) | Collect audit logs from Zendesk with Elastic Agent. | [#23157](https://github.com/elastic/integrations/pull/23157) |

[Back to the home page](../README.md)

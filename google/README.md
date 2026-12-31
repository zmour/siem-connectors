# Google SecOps

You need [uv](https://docs.astral.sh/uv/) and an API key of your Google SecOps SOAR instance.

1. Get the official repository and its `mp` tool:

```bash
git clone --depth 1 https://github.com/chronicle/content-hub.git
uv tool install mp --from git+https://github.com/chronicle/content-hub.git#subdirectory=packages/mp
mp config --root-path "$PWD/content-hub"
mp login --api-root https://<your-instance>.siemplify-soar.com --api-key <your-api-key>
```

2. Download the `.zip` of the integration from its folder and unzip it in the community folder:

```bash
unzip figma.zip -d content-hub/content/response_integrations/third_party/community/
```

3. Send it to your instance. The name is the name of the folder:

```bash
mp push integration figma
```

4. In Google SecOps, open the integration, fill in its parameters and run **Ping**.

## 46 integrations

One folder and one pull request for each.

| Integration | What it does | Pull request |
|---|---|---|
| [1Password](one_password) | 1Password is a password manager for companies. Use the integration to find failed sign-ins, who read a shared item, and who changed a member, a vault or a setting. It needs a Business plan. | [#1663](https://github.com/chronicle/content-hub/pull/1663) |
| [authentik](authentik) | authentik is an open source identity provider. Use the integration to find sign-ins, sign-in failures and configuration changes. | [#1611](https://github.com/chronicle/content-hub/pull/1611) |
| [Blacklens](blacklens) | blacklens.io is an attack surface management platform. Use the integration to find the alerts on external vulnerabilities, leaked accounts and exposed assets of a company. | [#1626](https://github.com/chronicle/content-hub/pull/1626) |
| [Buildkite](buildkite) | Buildkite is a CI/CD platform. Use the integration to find who created a token, changed a pipeline, a member or a setting of the organization. The audit log needs the Enterprise plan. | [#1612](https://github.com/chronicle/content-hub/pull/1612) |
| [Calendly](calendly) | Calendly is a meeting scheduling platform. Use the integration to find who changed a user, a group, an API token or a setting of the organization. The activity log needs an Enterprise plan. | [#1646](https://github.com/chronicle/content-hub/pull/1646) |
| [Checkmarx One](checkmarx_one) | Checkmarx One is an application security platform. Use the integration to find who signed in, changed a project or changed the state of a finding. | [#1601](https://github.com/chronicle/content-hub/pull/1601) |
| [Cursor](cursor) | Cursor is a code editor with AI agents. Use the integration to find who signed in, changed a role, created an API key, or changed the privacy mode, a hook or an MCP server of the team. It needs an Enterprise plan. | [#1648](https://github.com/chronicle/content-hub/pull/1648) |
| [Dolibarr](dolibarr) | Dolibarr is an open source ERP and CRM. Use the integration to find who created, changed or deleted a user, a third party, a bank account or an invoice. It needs Dolibarr 20 or later. | [#1625](https://github.com/chronicle/content-hub/pull/1625) |
| [Doppler](doppler) | Doppler is a secrets management platform. Use the integration to find who changed a secret, a config, a project or an access right. | [#1609](https://github.com/chronicle/content-hub/pull/1609) |
| [Dropbox Business](dropbox_business) | Dropbox Business is a file sharing platform. Use the integration to find the sign-ins of a team, the files and links shared, and the changes to members, devices and policies. | [#1620](https://github.com/chronicle/content-hub/pull/1620) |
| [Entro Security](entro) | Entro Security finds and protects secrets and non-human identities. Use the integration to find the exposed secrets of a period: type, line and scan request. The value of the secrets is never returned. | [#1628](https://github.com/chronicle/content-hub/pull/1628) |
| [ERPNext](erpnext) | ERPNext is an open source ERP built on the Frappe Framework. Use the integration to find the sign-ins of an account, who changed a document and who exported data. | [#1610](https://github.com/chronicle/content-hub/pull/1610) |
| [Fastly](fastly) | Fastly is a content delivery network with edge security. Use the integration to find who signed in, created a token, or activated a version of a service. | [#1650](https://github.com/chronicle/content-hub/pull/1650) |
| [Figma](figma) | Figma is a design platform. Use the integration to find who signed in, exported a file, opened a link to everyone, created a token or changed a security setting. The activity log needs an Enterprise plan. | [#1644](https://github.com/chronicle/content-hub/pull/1644) |
| [Filewall for Microsoft 365](filewall) | Filewall by ODI-X removes active content from the files of Microsoft 365. Use the integration to find the attachments and files that were blocked, sanitized or released. | [#1623](https://github.com/chronicle/content-hub/pull/1623) |
| [FusionAuth](fusionauth) | FusionAuth is a customer identity platform. Use the integration to find the sign-ins of an account and the actions of administrators. | [#1600](https://github.com/chronicle/content-hub/pull/1600) |
| [HackerOne](hackerone) | HackerOne runs bug bounty and vulnerability disclosure programs. Use the integration to find the reports that changed in the last hours, with their state, severity and weakness. | [#1660](https://github.com/chronicle/content-hub/pull/1660) |
| [HCP Terraform](hcp_terraform) | HCP Terraform runs Terraform for teams. Use the integration to find who started a run, overrode a policy, or changed a variable, a token or the single sign-on. The audit trail keeps 14 days and needs a paid edition. | [#1645](https://github.com/chronicle/content-hub/pull/1645) |
| [Hoxhunt](hoxhunt) | Hoxhunt trains people against phishing and sorts the emails that they report. Use the integration to find the recent incidents, their severity, their state and the number of people who reported them. | [#1658](https://github.com/chronicle/content-hub/pull/1658) |
| [Iru](iru) | Iru, formerly Kandji, is an Apple device management platform. Use the integration to find who changed a blueprint, a library item or an API token, and who read a recovery key. | [#1616](https://github.com/chronicle/content-hub/pull/1616) |
| [JumpCloud](jumpcloud) | JumpCloud is a cloud directory platform. Use the integration to find sign-ins, single sign-on, RADIUS, LDAP and device events, and the changes made by administrators, in Directory Insights. | [#1613](https://github.com/chronicle/content-hub/pull/1613) |
| [KnowBe4 Defend](knowbe4_defend) | KnowBe4 Defend, formerly Egress Defend, protects inbound email. Use the integration to find dangerous emails, the users who clicked their links and the emails reported as phishing. | [#1621](https://github.com/chronicle/content-hub/pull/1621) |
| [Kolide](kolide) | Kolide, now 1Password Device Trust, checks the security of a device before a sign-in. Use the integration to find who exempted a device, changed a check or registered a device. | [#1661](https://github.com/chronicle/content-hub/pull/1661) |
| [LaunchDarkly](launchdarkly) | LaunchDarkly is a feature management platform. Use the integration to find who changed a flag, a project, a member or an access token. | [#1599](https://github.com/chronicle/content-hub/pull/1599) |
| [Linear](linear) | Linear is an issue tracker for software teams. Use the integration to find who signed in, from which country, or changed a member or a setting of the workspace. The audit log needs an Enterprise plan and keeps 90 days. | [#1652](https://github.com/chronicle/content-hub/pull/1652) |
| [MailRisk](mailrisk) | MailRisk by Secure Practice rates the emails that users report. Use the integration to find reported emails, their risk, links and attachments. | [#1622](https://github.com/chronicle/content-hub/pull/1622) |
| [Make](make) | Make is a no-code automation platform. Use the integration to find who created a key or a connection, or changed a scenario of the organization. The audit logs need an Enterprise plan. | [#1654](https://github.com/chronicle/content-hub/pull/1654) |
| [Mistral AI](mistral_ai) | Mistral AI is an AI platform. Use the integration to find who created an API key or changed a member, a workspace or an agent. It uses the Admin API, which Mistral AI marks as beta. | [#1602](https://github.com/chronicle/content-hub/pull/1602) |
| [Monday](monday) | Monday is a work management platform. Use the integration to find who signed in, exported a board or changed a security setting of the account. The audit logs need an Enterprise plan. | [#1655](https://github.com/chronicle/content-hub/pull/1655) |
| [NetBird](netbird) | NetBird is a zero trust network access platform. Use the integration to find who changed a policy, a peer, a setup key or a user, and who signed in. | [#1603](https://github.com/chronicle/content-hub/pull/1603) |
| [Nextron THOR](nextron_thor) | Nextron THOR is a compromise assessment scanner. Use the integration to find the scans of a period, with the host, the state and the number of alerts, warnings and notices. | [#1629](https://github.com/chronicle/content-hub/pull/1629) |
| [NinjaOne](ninja_one) | NinjaOne manages computers and servers from a distance. Use the integration to find the sign-ins of technicians, remote sessions, scripts and triggered conditions of the last hours. | [#1659](https://github.com/chronicle/content-hub/pull/1659) |
| [Odoo](odoo) | Odoo is a business management suite. Use the integration to find the sessions of users, and who changed a contact, a bank account, an order or an invoice. It needs Odoo 19 or later. | [#1624](https://github.com/chronicle/content-hub/pull/1624) |
| [OneSignal](one_signal) | OneSignal sends push notifications, emails and text messages. Use the integration to find who sent a message, invited a member or changed a segment. The audit logs need an Enterprise plan and keep 90 days. | [#1647](https://github.com/chronicle/content-hub/pull/1647) |
| [OpenAI](open_ai) | OpenAI provides AI models through an API platform. Use the integration to find who signed in, created an API key or a service account, or changed a project of the organization. The audit logs must be turned on first. | [#1662](https://github.com/chronicle/content-hub/pull/1662) |
| [Postman](postman) | Postman is an API platform. Use the integration to find who signed in, created an API key, or changed a member, a role or a workspace of the team. The audit logs need an Enterprise plan. | [#1615](https://github.com/chronicle/content-hub/pull/1615) |
| [Pulumi Cloud](pulumi_cloud) | Pulumi Cloud is an infrastructure as code platform. Use the integration to find who changed a stack, a member, a team or an access token. The audit logs need the Enterprise or Business Critical edition. | [#1618](https://github.com/chronicle/content-hub/pull/1618) |
| [RingCentral](ringcentral) | RingCentral is a cloud telephony and meeting platform. Use the integration to find who changed a user, a role, a forwarding rule or a security setting of the account. | [#1617](https://github.com/chronicle/content-hub/pull/1617) |
| [Salesforce Marketing Cloud](salesforce_marketing_cloud) | Salesforce Marketing Cloud Engagement is a marketing platform. Use the integration to find the sign-ins of its users and the changes they made. Audit Trail must be enabled in the account. | [#1619](https://github.com/chronicle/content-hub/pull/1619) |
| [Smartsheet](smartsheet) | Smartsheet is a work management platform. Use the integration to find who shared, exported or deleted a sheet, or authorized an access token. It needs the Event Reporting option. | [#1651](https://github.com/chronicle/content-hub/pull/1651) |
| [Snyk](snyk) | Snyk finds vulnerabilities in code, open source packages and containers. Use the integration to find who ignored an issue, removed a project, created a service account or changed the single sign-on. | [#1656](https://github.com/chronicle/content-hub/pull/1656) |
| [Stripe](stripe) | Stripe is a payment platform. Use the integration to find disputes, fraud warnings, payouts, new bank accounts and other events of the account. The events can hold personal data of your customers. | [#1614](https://github.com/chronicle/content-hub/pull/1614) |
| [TeamViewer](team_viewer) | TeamViewer is a remote access tool. Use the integration to find who opened a session to which device, or changed a policy or a user. The event log needs a Tensor or Corporate license. | [#1657](https://github.com/chronicle/content-hub/pull/1657) |
| [Tines](tines) | Tines is a workflow automation platform. Use the integration to find who changed a story, a credential, a team or a setting of the tenant. | [#1649](https://github.com/chronicle/content-hub/pull/1649) |
| [Webflow](webflow) | Webflow is a website builder. Use the integration to find who signed in, joined the workspace, or got a new role. The audit logs need an Enterprise workspace. | [#1653](https://github.com/chronicle/content-hub/pull/1653) |
| [Weights and Biases](weights_and_biases) | Weights and Biases is a platform for machine learning teams. Use the integration to find who signed in, created an API key, read a model or deleted a project. | [#1627](https://github.com/chronicle/content-hub/pull/1627) |

[Back to the home page](../README.md)

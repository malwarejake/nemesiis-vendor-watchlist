# IIS-dependent vendor software and CVE-2026-142748 (NemesIIS)

A CycloneDX 1.6 catalog of vendor software that uses, or requires, Microsoft IIS. Each product has a VEX record against CVE-2026-142748. The goal is to help you find affected software in client environments faster than vulnerability scanners update.

**Status:** round 1 of research, assessed 2026-12-09, updated 2026-12-10. 57 products. 50 `affected`, 7 `in_triage`.

This is a catalog of product roles and configurations. It is not an asset inventory and it does not prove any specific host is vulnerable.

## The vulnerability in brief

| Item | Detail |
| --- | --- |
| CVE | CVE-2026-142748, "NemesIIS" |
| Disclosed | 2026-12-08 (Microsoft Patch Tuesday) |
| Severity | CVSS 3.1 score 9.8, critical. CWE-94 code injection |
| Flaw location | ASP.NET runtime compilation (System.Web) in .NET Framework. It is not a flaw in IIS itself |
| Affected runtimes | .NET Framework 3.5 and 4.6.2 to 4.8.1 |
| Not affected | ASP.NET Core on .NET 5 and later |
| Reachability | A stock IIS site with ASP.NET enabled |
| Fix | The 2026-12-08 .NET Framework security update, then a restart |
| Fixed builds | 4.8.4813.0 (.NET Framework 4.8) and 4.8.9366.0 (4.8.1). Confirm in the Microsoft guide |
| Exploitation | Reported in the wild from 2026-12-08 and 2026-12-09 |
| CISA KEV | Several sources report a listing on 2026-12-09. Verify at CISA |

The fix is a host patch. Vendors do not need to ship product updates for it.

## How to use this catalog

"Uses IIS" is necessary but not sufficient. A host is exposed only when all three are true:

1. It runs IIS.
2. ASP.NET on .NET Framework is enabled on it.
3. It lacks the 2026-12-08 .NET Framework update.

Work through the list in this order:

1. Search contracts, CMDBs, RMM data and software inventories for the vendors and products below.
2. For each match, find the host that runs the web tier.
3. Check the ASP.NET IIS feature and the .NET Framework build on that host.
4. Patch and restart. Use WAF rules only as a stopgap.

Start with P1 and the Microsoft roles. Honeypot operators reported attempts against SharePoint and Exchange.

## Priority tiers

| Tier | Meaning | Count |
| --- | --- | --- |
| P1 | Vendor documents IIS plus the ASP.NET Framework feature, or the product is an ASP.NET Framework application, or a credible report of in-the-wild compromise exists. Check these hosts first | 35 |
| P2 | IIS is documented as required. The ASP.NET feature is not stated in the retrieved text. Check the host | 11 |
| P3 | IIS is optional or proxy-only, or the installer feature list excludes ASP.NET. Lower priority, still check the host | 6 |
| P4 | Anecdotal, partner-only, or no IIS mention. Triage before acting | 5 |

## Evidence tiers

| Tier | Meaning |
| --- | --- |
| 1 | Vendor install or prerequisite documentation requires IIS |
| 2 | Vendor documentation supports IIS as an optional host or proxy |
| 3 | Vendor documentation or marketing shows IIS handled by the installer |
| 4 | Forum, partner or third-party report |

## P1: IIS plus ASP.NET Framework documented, or credible report of exploitation

| Vendor | Product | Version | IIS relationship | ASP.NET Framework | Tier | State | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Bentley | AssetWise CONNECT Edition | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.bentley.com/LiveContent/web/AssetWise%20CONNECT%20Edition%20Implementation%20Guide%20WebHelp-v2/en/GUID-9131F005-126A-460B-BBC1-162D2CEFFA99.html) |
| Citrix | StoreFront | n/a | Required by installer or role | Enabled by installer | 1 | affected | [docs](https://docs.citrix.com/en-us/storefront/current-release/storefront%E2%84%A2-current-release.pdf#page=366) |
| Click Studios | Passwordstate web server and App Server | n/a | Installer enables it | App is ASP.NET Framework | 1 | affected | [docs](https://www.clickstudios.com.au/docs/installation/passwordstate-installation/) |
| ConnectWise | Automate server | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.connectwise.com/ConnectWise_Automate/ConnectWise_Automate_Documentation/020/010/030) |
| Delinea | Secret Server (on-premises) | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.delinea.com/online-help/secret-server/setup/system-requirements/index.htm) |
| DevExpress | Report and Dashboard Server | n/a | Required for hosting | App is ASP.NET Framework | 1 | affected | [docs](https://docs.devexpress.com/ReportServer/15366/product-information/system-requirements) |
| DNN Community | DNN Platform | n/a | Required for hosting | App is ASP.NET Framework | 1 | affected | [docs](https://docs.dnncommunity.org/content/getting-started/setup/requirements/index.html) |
| Esri | ArcGIS Web Adaptor (IIS) | 12.0 | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://enterprise.arcgis.com/en/web-adaptor/12.0/install/iis/automatically-enable-iis-components.htm) |
| Genesys | Customer Interaction Center web administration | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://help.genesys.com/cic/mergedProjects/wh_tr/mergedProjects/wh_tr_web_administrator/desktop/win2016_install_iis_and_asp.net_modules.htm) |
| Hyland | OnBase Web Server and Application Server | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://support.hyland.com/r/OnBase/Installation-Requirements/Foundation-23.1/Installation-Requirements/Application-Server/Notes-on-Dedicated-Server-Hardware) |
| Hyland | Web VNA | 1.5 | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.hyland.com/WVNA/en_US/1.5/Print/Web_VNA_Technical_Specifications_1.5.x.pdf) |
| Infor | Optiva server | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.infor.com/csplmproc/2023.x/en-us/optolh/optig/dmv1585847548744.html) |
| Ivanti | Automation web server components | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://help.ivanti.com/res/help/en_US/IA/2022/GS/GettingStarted/IA/Software.htm) |
| Johnson Controls | Metasys server software | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.johnsoncontrols.com/bas/r/Metasys/en-US/NAE85-Installation-and-Upgrade-Guide/11.0/Appendix-Windows-features-needed-by-the-software) |
| Kentico | Kentico CMS 9 to 12 | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.kentico.com/k12/installation/system-requirements/configuring-iis-for-the-installation-of-kentico) |
| Keyfactor | ACME server | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://software.keyfactor.com/Guides/ACME/Content/ACME/Install-IIS.htm) |
| Laserfiche | Laserfiche web components (Forms, Web Client, Workflow, Quick Fields Server) | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://doc.laserfiche.com/laserfiche.documentation/12/userguide/en-us/content/install-forms-iis-components.htm) |
| Microsoft | Dynamics 365 Business Central Web Server components | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/deployment/configure-iis) |
| Microsoft | Dynamics GP Web Components | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://learn.microsoft.com/en-us/dynamics-gp/web-components/prerequisite-software) |
| Microsoft | Exchange Server Mailbox role | Subscription Edition | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://learn.microsoft.com/exchange/plan-and-deploy/prerequisites) |
| Microsoft | Office Online Server | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://learn.microsoft.com/officeonlineserver/deploy-office-online-server) |
| Microsoft | SharePoint Server | Subscription Edition | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://learn.microsoft.com/sharepoint/install/software-requirements-for-sharepoint-servers-for-sharepoint-server-subscription-edition) |
| Microsoft | Windows Server Update Services server role | n/a | Required by installer or role | Named in third-party advisory | 1 | affected | [docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/1-install-the-wsus-server-role?tabs=server-manager) |
| Nintex | K2 and Nintex Automation (on-premises) | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://help.nintex.com/en-US/k2five/icg/5.3/Content/Plan/WinSvrRolesFeatures.htm) |
| Oracle | Health Sciences CRF Submit servers | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.oracle.com/health-sciences/crfs-621/system-requirements/217813.htm) |
| Oracle | OPERA 5 property management | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.oracle.com/cd/E53533_01/opera_5_5_1_0_core_help/installing_the_IIS_web_server.htm) |
| PowerSchool | eFinancePlus | n/a | Unverified | Reported by third party | 4 | in_triage | [X post](https://x.com/N805DN/status/2130862224553988197) |
| PowerSchool | eSchoolPlus | n/a | Unverified | Reported by third party | 4 | in_triage | [X post](https://x.com/N805DN/status/2130862224553988197) |
| Progress | MOVEit Transfer | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.ipswitch.com/MOVEit/Transfer2019_1/ReleaseNotes/en/49302.htm) |
| Progress | Sitefinity CMS | n/a | Required for hosting | App is ASP.NET Framework | 1 | affected | [docs](https://www.progress.com/support/sitefinity-system-requirements) |
| Progress | Telerik Report Server (.NET Framework edition) | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.telerik.com/report-server/implementer-guide/setup/system-requirements) |
| Sitecore | Experience Platform (XP 10.x) | n/a | Required for hosting | App is ASP.NET Framework | 1 | affected | [docs](https://doc.sitecore.com/xp/en/developers/105/guides/quick-installation-guide-for-a-developer-workstation/server-requirements.md) |
| Sophos | SafeGuard Enterprise server | 8.3 | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://docs.sophos.com/esg/sgn/8-3/admin/en-us/esg/SafeGuard-Enterprise/concepts/Installation_prerequisistes.html) |
| Umbraco | Umbraco CMS 7.x and 8.x (ASP.NET Framework) | n/a | Required for hosting | App is ASP.NET Framework | 1 | affected | [docs](https://our.umbraco.com/DOCUMENTATION/Fundamentals/Setup/Requirements/) |
| Veeam | Backup Enterprise Manager (Windows) | n/a | Required by installer or role | Required (vendor doc) | 1 | affected | [docs](https://helpcenter.veeam.com/docs/backup/em/system_requirements.html?ver=100) |

## P2: IIS required, ASP.NET not stated

| Vendor | Product | Version | IIS relationship | ASP.NET Framework | Tier | State | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Autodesk | Vault Server | 2026 | Required by installer or role | Not stated | 1 | affected | [docs](https://help.autodesk.com/cloudhelp/2026/ENU/Vault-Install/files/GUID-ECD4A36F-582C-4413-A990-2989787FB6DD.htm) |
| Ivanti | Endpoint Security server | 8.6 | Required by installer or role | Not stated | 1 | affected | [docs](https://help.ivanti.com/ht/help/en_US/IES/86/Server-Install/software-requirements.htm) |
| Ivanti | Workspace Control Management Portal | 2024 | Required by installer or role | Not stated | 1 | affected | [docs](https://help.ivanti.com/res/help/en_US/IWC/2024/API/Content/Prerequisites.htm) |
| Kaseya | VSA server (9.x) | 9 | Required by installer or role | Not stated | 1 | affected | [docs](https://help.vsa9.kaseya.com/help/Content/VSA/install/10450.htm) |
| Microsoft | Configuration Manager IIS site system roles | n/a | Required by installer or role | Not stated | 1 | affected | [docs](https://learn.microsoft.com/en-nz/intune/configmgr/core/plan-design/network/prepare-windows-servers) |
| Oracle | EPM System Data Relationship Management | 11.1.2 | Required by installer or role | Not stated | 1 | affected | [docs](https://docs.oracle.com/cd/E36352_01/epm.1112/epm_install_start_here_11121/ch06s03s02.html) |
| Progress | Corticon Server for .NET web services | 7.1 | Required by installer or role | Not stated | 1 | affected | [docs](https://docs.progress.com/bundle/corticon-web-services-7-1/page/topics/web-services/web-services-on-.net.html) |
| Progress | WS_FTP Server | n/a | Installer enables it | Not stated | 3 | affected | [docs](https://Progress.com/resources/papers/ws-ftp-server-data-sheet) |
| SolarWinds | Engineer's Toolset for the Web | 2026.4 | Required by installer or role | Not stated | 1 | affected | [docs](https://documentation.solarwinds.com/en/success_center/ets-web/content/system_requirements/ets-web_2026-4_system_requirements.htm) |
| SolarWinds | Enterprise Operations Console | 2023.2 | Required by installer or role | Not stated | 1 | affected | [docs](https://documentation.solarwinds.com/en/success_center/eoc/content/system_requirements/eoc_2023-2_system_requirements.htm) |
| SolarWinds | Storage Resource Monitor | 2023.2 | Required by installer or role | Not stated | 1 | affected | [docs](https://documentation.solarwinds.com/en/success_center/srm/content/system_requirements/srm_2023-2_system_requirements.htm) |

## P3: optional, proxy-only or ASP.NET excluded

| Vendor | Product | Version | IIS relationship | ASP.NET Framework | Tier | State | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claris | FileMaker Server (Windows) | n/a | Required by installer or role | Not stated | 1 | affected | [docs](https://help.claris.com/en/server-installation-configuration-guide/content/enabling-iis-windows.html) |
| Grafana Labs | Grafana behind an IIS reverse proxy | n/a | Optional web tier or proxy | Not required | 2 | affected | [docs](https://grafana.com/tutorials/iis/) |
| Ivanti | User Workspace Manager server products | 2025 | Required by installer or role | Not stated | 1 | affected | [docs](https://help.ivanti.com/ap/help/en_US/dtn/2025/Content/Install%20and%20Configure/Prerequisites.htm) |
| JetBrains | TeamCity On-Premises behind an IIS reverse proxy | n/a | Optional web tier or proxy | Unverified | 2 | affected | [docs](https://support.jetbrains.com/hc/en-us/articles/40039612374290-Artifact-publishing-fails-when-IIS-is-used-as-a-reverse-proxy) |
| Lansweeper | Lansweeper Classic web console | n/a | Required only if full IIS is chosen | Not stated | 2 | affected | [docs](https://docs.lansweeper.com/classic/docs/install-iis-internet-information-services) |
| SAP | Crystal Reports Server, OEM edition (unmanaged Report Application Server) | 2025 | Optional web tier or proxy | Unverified | 2 | affected | [docs](https://help.sap.com/doc/e0c09430b6f5423d8b5b50e5aa0bf89e/2025/en-US/5535cfc84a2d42f4ba14e2c106fba10a.pdf#page=4) |

## P4: in triage

| Vendor | Product | Version | IIS relationship | ASP.NET Framework | Tier | State | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CyberArk | Password Vault Web Access (PVWA) | n/a | Unverified | Unverified | 4 | in_triage | [docs](https://nshielddocs.entrust.com/interops-docs/cyberark-pas/cyberark-deployment.html) |
| Elastic | Kibana behind an IIS reverse proxy | 7.15 | Unverified | Unverified | 4 | in_triage | [docs](https://discuss.elastic.co/t/kibana-standard-security-and-reverse-proxy-requires-login-multiple-times/286404) |
| Epicor | Epicor ERP application server | 10 | Unverified | Unverified | 4 | in_triage | [docs](https://www.epiusers.help/t/the-server-is-not-responding-error-cannot-connect-to-application-server/114197) |
| Microsoft | Remote Desktop Web Access role | n/a | Unverified | Named in third-party advisory | 4 | in_triage | [docs](https://ethiack.com/info-hub/research/nemesiis-cve-2026-142748) |
| Optimizely | CMS 11 and earlier (ASP.NET WebForms) | n/a | Unverified | App is ASP.NET Framework | 4 | in_triage | [docs](https://docs.developers.optimizely.com/content-management-system/v11.0.0-cms/docs/system-requirements-for-optimizely) |

## Data file

All records live in [`iis-vendor-inventory-v2.cdx.json`](iis-vendor-inventory-v2.cdx.json). Each product is an `application` component. IIS is a `platform` component and ASP.NET Framework is a `framework` component. The `dependencies` array links each product to IIS, and to ASP.NET when the evidence is positive. Each product has one entry in `vulnerabilities`. One extra entry covers the ASP.NET Framework platform itself.

The `analysis.detail` field on each record is a short narrative. It states whether IIS was a dependency of the software install.

### State mapping

CycloneDX `analysis.state` has no `affected` value. The file handles this as follows:

| Catalog state | How it is encoded |
| --- | --- |
| `affected` | `affects[].versions[].status = affected`, `analysis.response = ["update"]`, no `analysis.state`, and the property `iis-inventory:state = affected` |
| `in_triage` | `analysis.state = in_triage` and the property `iis-inventory:state = in_triage` |

If a strict VEX consumer needs a native state, map `affected` to `exploitable`.

### Custom properties

| Property | Values |
| --- | --- |
| `iis-inventory:state` | `affected`, `in_triage` |
| `iis-inventory:evidence-tier` | 1 to 4 |
| `iis-inventory:category` | How the IIS link was established |
| `iis-inventory:install-dependency` | `required_for_named_role`, `required_for_hosting`, `required_if_full_iis_selected`, `optional_web_tier`, `installer_handles_iis`, `unverified` |
| `iis-inventory:aspnet-framework` | `required_by_vendor_doc`, `enabled_by_installer`, `application_is_aspnet_framework`, `named_in_third_party_advisory`, `not_stated`, `not_required`, `unverified` |
| `iis-inventory:nemesiis-priority` | `P1` to `P4` |
| `iis-inventory:versions-documented` | Release range the vendor documentation covers, when it is limited |
| `iis-inventory:aliases` | Alternate product names, for searching |

### Query examples

These use [jq](https://jqlang.github.io/jq/).

List vendor and product for every P1 record:

```sh
jq -r '
  . as $b
  | .vulnerabilities[]
  | select(any(.properties[]?; .name == "iis-inventory:nemesiis-priority" and .value == "P1"))
  | .affects[0].ref as $r
  | $b.components[] | select(."bom-ref" == $r)
  | [.supplier.name, .name] | @tsv
' iis-vendor-inventory-v2.cdx.json
```

List every product still in triage:

```sh
jq -r '.vulnerabilities[] | select(.analysis.state == "in_triage") | .affects[0].ref' iis-vendor-inventory-v2.cdx.json
```

Print search terms (vendor, product, aliases) for contract searches:

```sh
jq -r '
  .components[] | select(.type == "application")
  | [.supplier.name, .name, (([.properties[]? | select(.name == "iis-inventory:aliases") | .value] | first) // "")]
  | @tsv
' iis-vendor-inventory-v2.cdx.json
```

## Known limits

- **Obviously Incomplete.** Coverage is broad, not complete. Absence from this list does not mean a product avoids IIS.
- **Older documentation.** MOVEit (2018 and 2019.1), Veeam Enterprise Manager (v10), Sophos SafeGuard 8.3, Hyland Web VNA 1.5 and Oracle EPM 11.1.2 rely on older release docs. Check the version you run.
- **Third-party evidence.** WSUS and RD Web Access ASP.NET status rests on a third-party write-up (Ethiack). Confirm against Microsoft documentation.
- **PowerSchool.** eFinancePlus and eSchoolPlus are P1 on a single social media report of three compromised servers. PowerSchool documentation is behind customer login and was not reviewed, so both stay `in_triage` at evidence tier 4 until a customer or host confirms IIS and ASP.NET Framework.
- **Esri.** ASP.NET evidence for ArcGIS Web Adaptor comes from 10.x help pages. The 12.0 component list was not retrieved.
- **Inferred names.** The Genesys, Oracle CRF Submit and Johnson Controls Metasys product names come from documentation titles. Confirm the product before acting.
- **Passwordstate.** Click Studios documents IIS and .NET Framework 4.8.1 but does not name the ASP.NET 4.x IIS feature. The ASP.NET Framework status is inferred from the runtime and web.config. Check the host.
- **Lansweeper.** Whether IIS Express is affected is unresolved.
- **No product identifiers.** CPE and purl values are omitted until they can be checked against NVD.

## Not yet researched

AD CS web enrollment and NDES, SCOM and Service Manager web consoles, BizTalk, Skype for Business, Duo and RSA IIS agents, BeyondTrust, WhatsUp Gold, Commvault, M-Files, DocuWare, iManage, Relativity, ProjectWise, Teamcenter, AVEVA, Siemens WinCC, Rockwell FactoryTalk, GE Proficy, Sage, Infor ERP, and a sweep of the CISA KEV catalog.

## Related CVE (out of scope)

CVE-2026-145705, "IIS2Bleed", is an HTTP.sys information disclosure rated 7.5 by Microsoft. Researchers chained it to remote code execution on IIS. It affects HTTP.sys hosts beyond IIS and is not assessed here.

## Contributing

Pull requests that add or correct a product are welcome. Each record needs:

1. A vendor documentation link, or a labeled third-party link for tier 4.
2. An evidence tier and an ASP.NET Framework status, with "not stated" used honestly.
3. A one-paragraph narrative that says whether IIS was an install dependency.

Do not promote an `in_triage` record to `affected` without vendor documentation.

## Sources

- [Microsoft Security Update Guide, CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)
- [Help Net Security](https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/)
- [Ethiack research](https://ethiack.com/info-hub/research/nemesiis-cve-2026-142748)
- [Wiz analysis](https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability)
- [CERT-EU advisory 2026-024](https://cert.europa.eu/publications/security-advisories/2026-024/)
- [Huntress report](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- Per-product vendor documentation links are in each table above and in the data file.

## Disclaimer

This catalog is based on public documentation as of 2026-12-09. It is provided as is, with no warranty. Verify each finding on the host before arguing with a vendor. This list is DEFINITELY not complete. Use at your own risk. Add to the repo and submit corrections. We're all in this together. 

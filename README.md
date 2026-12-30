# Microsoft Security Assessment Workbook

An interactive starting point for assessing Microsoft security configuration and investigating activity across identities, endpoints, cloud resources, applications, and hybrid infrastructure.

AI-assisted attacks and security testing can accelerate the discovery and exploitation of weaknesses. This workbook brings together information that an incident response team might ask to review, catalog, or document. Use it to prepare for an incident, identify hardening opportunities, or support an initial assessment during a suspected or known attack.

**Status: early draft.** Queries, table availability, permissions, and behavior vary between environments. The workbook has not been tested at large enterprise scale. Large environments may need additional filters, shorter time ranges, or query optimization. A capable large language model can help adapt and improve the workbook for a particular environment, but review and test its changes before relying on them. Do not send sensitive tenant data to an AI service unless your organization's policies permit it.

The workbook is not a substitute for a formal incident response engagement. When a breach is confirmed or highly likely, engage qualified incident responders and threat hunters to investigate persistence, determine scope, and develop eviction and recovery plans.

## What is included

The workbook brings these solution areas together in separate tabs:

- Assessment Summary and XDR Incidents and Alerts
- Microsoft Entra and Defender for Identity
- Defender for Endpoint and Defender Vulnerability Management
- Azure and Defender for Cloud
- Sentinel Operational Readiness and Behavioral Analytics
- Cloud Applications and OAuth, and Agent 365
- Defender for Office 365, Microsoft Purview and Microsoft 365 Audit
- Windows and Hybrid Infrastructure

Views combine explanations, filters, tables, and timelines. Many charts support **time brushing**: drag across a portion of the chart to narrow the time range used by the related views, then reset the chart to return to the broader investigation range. Selecting rows can further focus related views. The default investigation range is 90 days, but it does not extend the retention of the underlying sources.

The workbook reads from Microsoft Defender Advanced Hunting, Log Analytics, and Azure Resource Graph. Available tables, schemas, retention, licensing, collection, and permissions depend on the tenant. Some configuration, effective-access, coverage, and recovery checks require separate authoritative sources and manual review.

## Data sources and coverage

| Source | Contribution |
| --- | --- |
| Defender Advanced Hunting | Defender activity, alerts, evidence, device and vulnerability data, cloud application activity, and supported agent and data-security information. |
| Log Analytics workspace | Collected Sentinel incidents and alerts, Entra sign-in and audit logs, Microsoft 365 audit, infrastructure events, and Sentinel health and ingestion records. |
| Azure Resource Graph | Accessible Azure resource inventory and selected Defender for Cloud assessments and configuration. |

Each view depends on the relevant tables being available and on the permissions, connectors, licensing, and retention configured for that source. Review manual follow-up notes in the workbook for checks not established by these views.

## Screenshots

<p align="center">
  <img src="images/01-defender-endpoint.png" alt="Defender for Endpoint inventory and activity timeline" width="75%">
</p>

<p align="center">
  <img src="images/02-incidents.png" alt="Incident timeline, filters, and case list" width="75%">
</p>

<p align="center">
  <img src="images/03-assessment-summary.png" alt="Workbook parameters, solution tabs, and assessment summary" width="75%">
</p>

<p align="center">
  <img src="images/04-entra-signins.png" alt="Microsoft Entra sign-in activity and user overview" width="75%">
</p>

## Deploy the workbook

1. Open **Workbooks** in the [Microsoft Defender portal](https://security.microsoft.com/).
2. Select **New workbook** or **Add workbook**.
3. Enter **Edit** mode.
4. Open **Manual edit**.
5. Switch to **Advanced Editor**.
6. Replace the existing JSON with the complete contents of [`Microsoft-Security-Assessment.workbook.json`](Microsoft-Security-Assessment.workbook.json).
7. Select **Apply**, then **Done Editing**.
8. Set the input parameters, including the Log Analytics workspace, investigation time range, and Defender table source. Then name and save the workbook if you have permission to do so.

Portal labels may vary. Turn on **Show Help** inside the workbook for guidance on its controls and individual tabs.

### Temporary use

If you cannot save a workbook in the target environment, you can attempt the same steps without the final save to use it temporarily in the current session. Unsaved changes can be lost when you leave or refresh.

Global Reader can be a starting point for read-only access, but it does **not** by itself guarantee that the workbook can be created or edited, or that all queries can read their underlying data. The Defender portal may require Workbooks management permissions even for an unsaved workbook. Advanced Hunting, workspace logs, and Azure resources each enforce their own access requirements; ask the environment owner for the appropriate permissions. See [Microsoft's Defender workbook prerequisites](https://learn.microsoft.com/en-us/defender-xdr/siem-defender-workbooks).

## Working with the results

- **Subscriptions** scope Resource Graph and workspace discovery; they do not automatically scope tenant-level Advanced Hunting.
- **Log Analytics Workspace** scopes workspace-backed views. **Defender Table Source** selects Advanced Hunting or Log Analytics where supported; equivalent tables and fields are not guaranteed in both.
- Most grids show up to 10,000 rows. Narrow the investigation range or filters when results may be truncated.
- **Hide Empty Tables** is an early implementation based on source-table checks over the full investigation range. It does not evaluate every brush, filter, or row selection; timelines and Resource Graph views remain visible. Set it to **No** when reviewing coverage or troubleshooting.
- An empty result, unavailable table, insufficient access, query error, and missing collection are not equivalent. None alone proves that an environment is secure or that no activity occurred.
- Advanced Hunting is subject to its own retention and access limits. Some views, including Agent 365 inventory and Purview insider risk data, require additional capabilities, configuration, and permissions.

**Known issue:** selecting multiple incidents can leave the Advanced Hunting Defender Alert Information view empty even when associated alerts exist. Investigate those alerts directly while this is being resolved.

## Adapting the workbook

The workbook JSON is ready to import and can be adapted in the workbook editor. Validate any changes against the intended tenant and data sources before use.

## Files

- `Microsoft-Security-Assessment.workbook.json`: workbook to import.
- `images/`: workbook screenshots.
- `README.md`: deployment and usage guidance.
- `LICENSE`: MIT license.

## License

MIT. See [LICENSE](LICENSE).

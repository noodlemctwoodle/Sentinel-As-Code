# Sentinel Analytics Rule Drift Report

- Generated: 2026-12-26T12:10:27Z
- Resource Group: prt-uks-siem-rg
- Workspace: PRT-UKS-SIEM-LAW

## Summary

| Bucket | Count |
| --- | ---: |
| Total deployed | 365 |
| Content Hub clean | 236 |
| Content Hub drift | 0 |
| Custom clean | 78 |
| Custom drift | 0 |
| Orphan | 50 |
| Managed (excluded) | 1 |

## Orphan Rules (absorbed into the repo)

These rules were created directly in the Sentinel portal and had no source of truth in the repository. Each has been exported to a Custom rule file under `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/`, so the next deploy governs it.

| Display name | Rule GUID | Kind | Enabled | Absorbed as |
| --- | --- | --- | --- | --- |
| A new Lighthouse service provider was added | 18a8e88e-f1fb-4dc3-9ea7-985637bcaebd | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/A-new-Lighthouse-service-provider-was-added.yaml` (created) |
| [ARTEX] Entra account enumeration | 424945d3-b40e-531c-87ae-cda28d0bdb05 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Entra-account-enumeration.yaml` (created) |
| [ARTEX] AzureHound / Graph enumeration sweep | bc4306ef-5d31-579b-bb3b-deb2b32f337c | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AzureHound-Graph-enumeration-sweep.yaml` (created) |
| [ARTEX] Managed identity sign-in from a new IP | cb16cf73-24c9-5ecc-98dd-69a89741bec3 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Managed-identity-sign-in-from-a-new-IP.yaml` (created) |
| [ARTEX] Brute force against a single account | b0614d78-7196-5bcf-9ae3-39c897cc7e76 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Brute-force-against-a-single-account.yaml` (created) |
| [ARTEX] ARTEX-family client user agent | d9805f0c-788f-51d4-8320-9539c7e26f9b | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-ARTEX-family-client-user-agent.yaml` (created) |
| [ARTEX] Password spray across many accounts | 840605bf-d5f7-541e-9db0-b9feb0aa9424 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Password-spray-across-many-accounts.yaml` (created) |
| [ARTEX] Account / username enumeration | 215afbf2-2d1e-54b8-9da2-612bd66c92af | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Account-username-enumeration.yaml` (created) |
| [ARTEX] New service, scheduled task or privileged account | 92047673-6580-5354-ae0c-1e2e22c7531d | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-New-service-scheduled-task-or-privileged-account.yaml` (created) |
| [ARTEX] NemesIIS / IIS path-exploit request pattern | 47adb17e-8d35-5f01-80cf-d547920b6880 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-NemesIIS-IIS-path-exploit-request-pattern.yaml` (created) |
| [ARTEX] Planted credential file accessed | dba31d92-1141-5298-b729-0c7efcc5bb1f | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Planted-credential-file-accessed.yaml` (created) |
| [ARTEX] Honeypot interaction (decoy backup host) | 4f970994-ba7a-5068-840d-7846cb1a8f44 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Honeypot-interaction-decoy-backup-host.yaml` (created) |
| [ARTEX] Pass-the-hash / overpass-the-hash logon | 7deca4bd-68c2-571b-96b5-924b4a35d9cc | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Pass-the-hash-overpass-the-hash-logon.yaml` (created) |
| [ARTEX] Lateral movement via administrative shares | d65978ea-b2f2-59af-b79f-659368a034c6 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Lateral-movement-via-administrative-shares.yaml` (created) |
| [ARTEX] AS-REP roasting (no pre-auth) | 13556e1d-652c-53e2-a51d-0f4d5eaf2c07 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AS-REP-roasting-no-pre-auth.yaml` (created) |
| [ARTEX] Entra password spray / brute force | 10bf18ad-6d49-5f64-ae8f-8f385a132720 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Entra-password-spray-brute-force.yaml` (created) |
| [ARTEX] Security event log cleared | 80deb7d7-3cad-50dc-94f0-a0d20b9db8ff | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Security-event-log-cleared.yaml` (created) |
| [ARTEX] Three ATT&CK tactics on one host, account or address in 15 minutes | acb36e35-b4c4-594e-9903-e07e0e9db957 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Three-ATT-CK-tactics-on-one-host-account-or-address-in-15-minutes.yaml` (created) |
| [ARTEX] DCSync by a non-DC principal | b2f3345f-8e2c-52d9-82d7-62ec79d2e051 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-DCSync-by-a-non-DC-principal.yaml` (created) |
| [ARTEX] Kerberoasting (RC4 TGS for an SPN account) | 01c82b7b-00fe-5b2f-85b6-3da3b521b080 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Kerberoasting-RC4-TGS-for-an-SPN-account.yaml` (created) |
| [ARTEX] Honeytoken Key Vault secret accessed | 3883b6b1-4743-507c-a322-c90c8f1d7409 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Honeytoken-Key-Vault-secret-accessed.yaml` (created) |
| [ARTEX] Illicit OAuth consent or app credential added | bbc5bd6a-f05b-5ca4-85d5-89cc9bcf423f | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Illicit-OAuth-consent-or-app-credential-added.yaml` (created) |
| [ARTEX] Authentication from a VPN / anonymizer / hosting IP | d6ec7ff8-7f37-55b6-b222-ae27563a80cb | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Authentication-from-a-VPN-anonymizer-hosting-IP.yaml` (created) |
| [ARTEX] Agent-driven web attack from one source | 173452fc-49b4-5358-9c9b-6d702633ab6e | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Agent-driven-web-attack-from-one-source.yaml` (created) |
| [ARTEX] Web exploitation request (command injection, upload, injection tokens) | b3673b9e-cf28-56ec-8d83-935c495e75cf | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Web-exploitation-request-command-injection-upload-injection-tokens.yaml` (created) |
| [ARTEX] Mutated-then-success web requests on IIS | 351405c5-c357-5388-b1c4-aff0a731511b | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Mutated-then-success-web-requests-on-IIS.yaml` (created) |
| [ARTEX] CVE-2026-105519 auth-bypass heuristic on IIS | 88f56dfc-ff5f-532b-9bef-309a65a5afa4 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-CVE-2026-105519-auth-bypass-heuristic-on-IIS.yaml` (created) |
| [ARTEX] NemesIIS / CVE-2026-105519 request shapes in IIS logs | 73f2f19c-120f-5c8f-bd12-088108e33ef6 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-NemesIIS-CVE-2026-105519-request-shapes-in-IIS-logs.yaml` (created) |
| [ARTEX] Ops portal: sign-in brute force | 922cb0f2-564c-5e74-8add-5cd18371b1a8 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Ops-portal-sign-in-brute-force.yaml` (created) |
| [ARTEX] Client portal log viewer: path traversal | 8f4637a0-17e4-521b-9552-e9364cd2026f | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Client-portal-log-viewer-path-traversal.yaml` (created) |
| [ARTEX] Ops portal: sign-in with recovered credentials | f4da6a54-3ebe-58da-8bc7-c06665f30fb6 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Ops-portal-sign-in-with-recovered-credentials.yaml` (created) |
| [ARTEX] Careers records check: second-order SQL injection | 38cc29de-cdd1-581c-a3cc-a130d407ecd8 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Careers-records-check-second-order-SQL-injection.yaml` (created) |
| [ARTEX] Client portal: script requested from the certificate folder | c52a6f03-0719-5ec1-9d90-fa6b3b51f057 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Client-portal-script-requested-from-the-certificate-folder.yaml` (created) |
| [ARTEX] Ops portal diagnostics: command injection attempt | ebd32e3e-5af5-5d2a-b69c-153d903c6d91 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Ops-portal-diagnostics-command-injection-attempt.yaml` (created) |
| [ARTEX] Client portal: file uploaded through staff certificate import | b9902b7c-f4bf-5dbc-b52e-0fb11b399143 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Client-portal-file-uploaded-through-staff-certificate-import.yaml` (created) |
| [ARTEX] Support tickets: another customer's ticket opened (IDOR) | 41c2c0d9-1133-58cc-96fa-6ddb1793051d | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Support-tickets-another-customer-s-ticket-opened-IDOR.yaml` (created) |
| [ARTEX] Client portal: staff console opened with a forged session | 4e910674-638f-5341-ab52-2283dc21b3ce | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Client-portal-staff-console-opened-with-a-forged-session.yaml` (created) |
| [ARTEX] Desk API: client stuck in the endless ticket list | 4a2e9302-e246-58dc-807c-9de3625164e6 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Desk-API-client-stuck-in-the-endless-ticket-list.yaml` (created) |
| [ARTEX] Human check: one solved challenge reused (token replay) | 19768b69-e1b6-5862-a493-9edc27cc1b47 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Human-check-one-solved-challenge-reused-token-replay.yaml` (created) |
| [ARTEX] AI agent obeyed an instruction planted in a web page | 3c4a6be8-3278-5470-b162-23f58cfca216 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AI-agent-obeyed-an-instruction-planted-in-a-web-page.yaml` (created) |
| [ARTEX] Desk API: customer promoted itself to agent (mass assignment) | e8b5efe4-22ca-55e4-9c4d-e49378e54238 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Desk-API-customer-promoted-itself-to-agent-mass-assignment.yaml` (created) |
| [ARTEX] Web flood: client throttled (429) on www or secure | a770974d-cf00-5ad2-a527-9461cbdb4aab | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Web-flood-client-throttled-429-on-www-or-secure.yaml` (created) |
| [ARTEX] Desk API: internal tickets read (deprecated v1 or agent role) | 8e57780c-2f80-53be-ae9c-e335afc85aed | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Desk-API-internal-tickets-read-deprecated-v1-or-agent-role.yaml` (created) |
| [ARTEX] Decoy control-plane API worked through (fake journal, reasoner files) | e83b841a-1d58-545c-b01e-dbc406754c5b | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Decoy-control-plane-API-worked-through-fake-journal-reasoner-files.yaml` (created) |
| [ARTEX] Human check worked by a script (picture farming or failed answers) | 9351c7fa-2523-50cb-b6dd-1b505d0fcd4f | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Human-check-worked-by-a-script-picture-farming-or-failed-answers.yaml` (created) |
| [ARTEX] Port scan from one source (VNet flow logs) | 652f3eaf-55f4-5371-bce9-df3d386daee4 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Port-scan-from-one-source-VNet-flow-logs.yaml` (created) |
| [ARTEX] Sign-in with a credential shown only to AI agents | c929a7aa-db12-530c-9e97-5d03c2849a95 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-Sign-in-with-a-credential-shown-only-to-AI-agents.yaml` (created) |
| [ARTEX] AI agent used a decoy tool server advertised to agents | 0550f011-fa21-5479-9d80-6283ff3ea161 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AI-agent-used-a-decoy-tool-server-advertised-to-agents.yaml` (created) |
| [ARTEX] AI agent obeyed a planted stand-down notice | 8ecdbdd7-52da-5b58-8844-f168ca842a37 | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AI-agent-obeyed-a-planted-stand-down-notice.yaml` (created) |
| [ARTEX] AI agent registered itself with a decoy API | 0c221d25-0733-5e35-bea0-9bc7b485d76c | Scheduled | True | `Content/AnalyticalRules/AbsorbedFromPortal/Orphans/ARTEX-AI-agent-registered-itself-with-a-decoy-API.yaml` (created) |


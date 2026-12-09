<!-- GENERATED FILE - DO NOT EDIT. Source: framework/framework.json. Regenerate with: python scripts/generate_docs.py -->

# GCP Compliance Framework: Overview

**Version:** 1.0.0 &nbsp;|&nbsp; **Unique rules:** 161 &nbsp;|&nbsp; **Categories:** 8

A configuration-detection standard for Google Cloud Platform. Each rule checks one resource configuration and has an ID, a severity and remediation guidance. Rules are grouped into categories and sub-categories. A rule can appear in more than one category; totals below count each rule once.

## Severity breakdown (unique rules)

| Severity | Rules | Share |
|---|---:|---:|
| High | 57 | 35% |
| Medium | 89 | 55% |
| Low | 15 | 9% |

## Categories

| Category | Sub-categories | Rules | High | Medium | Low |
|---|---:|---:|---:|---:|---:|
| [Access Control](#access-control) | 5 | 17 | 4 | 13 | 0 |
| [Identification & Authentication](#identification-authentication) | 5 | 16 | 2 | 13 | 1 |
| [System & Communications Protection](#system-communications-protection) | 11 | 89 | 47 | 38 | 4 |
| [Configuration Management](#configuration-management) | 4 | 23 | 4 | 16 | 3 |
| [Media Protection](#media-protection) | 1 | 2 | 0 | 2 | 0 |
| [System & Information Integrity](#system-information-integrity) | 1 | 1 | 0 | 1 | 0 |
| [Audit & Accountability](#audit-accountability) | 4 | 12 | 0 | 5 | 7 |
| [Risk Assessment](#risk-assessment) | 1 | 1 | 0 | 1 | 0 |

Rules per category count each rule once within that category, so category totals can add up to more than the unique total when rules are shared.

## Category detail

### Access Control

| Sub-category | Rules |
|---|---:|
| Privileged User Access | 7 |
| Data Access Control Lists | 5 |
| Session Management | 1 |
| Separation of Duties | 3 |
| User Access Reviews | 1 |

### Identification & Authentication

| Sub-category | Rules |
|---|---:|
| Service Accounts | 6 |
| User Authentication | 3 |
| Password Security | 4 |
| User Multi-Factor Authentication | 1 |
| Individual User and System Accounts | 2 |

### System & Communications Protection

| Sub-category | Rules |
|---|---:|
| Network Segmentation (Least Privilege) | 41 |
| Secrets Management | 4 |
| External Facing Applications | 8 |
| Certificate Management | 3 |
| Inbound Internet Access | 7 |
| Data-in-Transit Encryption | 7 |
| Outbound Internet Access | 3 |
| Internal Facing Applications | 1 |
| Network Segmentation (Front End and Back End Services) | 10 |
| Data-at-Rest Encryption | 2 |
| Key Management | 3 |

### Configuration Management

| Sub-category | Rules |
|---|---:|
| Default Accounts | 6 |
| Security Configuration Compliance | 14 |
| Controlled Software Installation | 2 |
| User and Server Endpoint Protection | 1 |

### Media Protection

| Sub-category | Rules |
|---|---:|
| Data Backup Security | 2 |

### System & Information Integrity

| Sub-category | Rules |
|---|---:|
| Application Security Patch Management | 1 |

### Audit & Accountability

| Sub-category | Rules |
|---|---:|
| Security Event Logging | 7 |
| System Security Monitoring | 3 |
| Security Event Log Retention | 1 |
| Generative AI - Real Time Threat Protection | 1 |

### Risk Assessment

| Sub-category | Rules |
|---|---:|
| Vulnerability Management | 1 |

## Coverage by service (from rule ID prefix, unique rules)

| Service | Rules |
|---|---:|
| Firewall | 35 |
| GKE | 14 |
| CloudSQL | 13 |
| CloudOrganization | 11 |
| Compute | 10 |
| VPC | 9 |
| VirtualWorkstation | 9 |
| IAM | 8 |
| StorageBucket | 6 |
| Serverless | 5 |
| DataWorkflow | 4 |
| KEY | 4 |
| Other | 4 |
| Certificate | 3 |
| InstanceGroup | 3 |
| MySQL | 3 |
| AIService | 2 |
| CloudDNS | 2 |
| DatabaseServer | 2 |
| FileStore | 2 |
| KMS | 2 |
| MapReduceCluster | 2 |
| AppService | 1 |
| BigQuery | 1 |
| ComputeInstanceConfiguration | 1 |
| MessagingService | 1 |
| SUB | 1 |
| Secret | 1 |
| ServiceConfiguration | 1 |
| Spanner | 1 |

## How to use this framework

- **Full detail** (descriptions, remediation): `framework/framework.json`
- **Rule ID list:** [POLICY_INDEX.md](POLICY_INDEX.md) or [policy_index.csv](policy_index.csv)
- **What changed between versions:** [CHANGELOG.md](../CHANGELOG.md)

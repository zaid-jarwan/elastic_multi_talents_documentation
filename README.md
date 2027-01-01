# Elastic MSSP · Multi-tenant SIEM

A managed security service provider (MSSP) needs to investigate alerts across several companies while each customer sees only its own data. This project brings company onboarding, endpoint monitoring and alert triage into a Kibana console backed by a shared Elasticsearch cluster.

[Console walkthrough](#console-walkthrough) · [Architecture](#architecture) · [Company isolation](#company-isolation) · [Validation](#evidence-and-acceptance) · [Project evolution](docs/PROJECT_EVOLUTION.md)

**Release candidate 0.2.3** · Production validation is ongoing. This repository contains documentation and synthetic examples only.

## Console walkthrough

An analyst selects a company before reviewing its alerts. In this example, an unusual sign-in is still open while a second investigation is already in progress. The company selector keeps the investigation in context. Access decisions belong to the backend.

![Demo console with a fictional company selected and alerts with severity and workflow status](images/overview.png)

*All three screenshots come from an offline demo. Company names, hosts, timestamps, package versions and alerts are fictional. The alert examples illustrate the interface and do not identify enabled rules.*

### Is the endpoint reporting?

Check the agent’s last contact before interpreting a quiet alert queue. In this example one agent is updating. A recent check-in confirms contact with Fleet, but the analyst still needs to find a recent event in the expected company namespace.

![Six simulated agents with their health and last check-in](images/agents.png)

### Is the expected source enabled?

Review the integrations assigned to the company policy. For a failed sign-in investigation, confirm that the relevant authentication events reach Elasticsearch and contain the fields the rule evaluates.

![Illustrative integration inventory with four enabled packages](images/sources.png)

## From the original lab to the current design

| Phase | Engineering outcome |
| --- | --- |
| Elastic foundation | Established log ingestion, Kibana navigation, Fleet enrollment, and detection-rule experimentation in an Elastic 8.x lab. |
| Tenant model | Mapped company identity to a space, data-stream namespace, roles, and agent policy. |
| Central platform | Moved the deployment design to a shared Elastic 9.x environment with TLS and a central Fleet Server. |
| MSSP workflows | Introduced company provisioning, explicit customer-account assignment, team access, enrollment, and approved integration templates through the console. |
| Detection ownership | Added company-scoped rule execution identities and a small enabled baseline alongside the installed prebuilt library. |
| Lifecycle and operations | Added provisioning recovery, suspension/reactivation, deletion previews, health checks, and archive workflows. |

## Architecture

```mermaid
flowchart LR
  A["Elastic Agents"] -->|Check-ins| F["Fleet Server"]
  F -->|Policies| A
  A -->|Events| E["Elasticsearch"]
  F -->|Fleet state| E
  K["Kibana console"] -->|Authorized requests| C["Controller"]
  C -->|Provisioning| E
  K -->|Search| E
```

Fleet manages agent policies and enrollment. Agents normally send collected events to Elasticsearch through the configured output. Fleet Server handles policy distribution separately. The console authenticates through Kibana and forwards authorized management requests to an internal controller.

| Component | Responsibility |
| --- | --- |
| Elasticsearch | Stores company data streams, alert indices, security roles, and lifecycle metadata. |
| Kibana | Hosts company spaces, dashboards, investigations, and the MSSP console. |
| Central Fleet Server | Provides one enrollment/control endpoint with a separate agent policy per company. |
| Internal controller | Applies authorized company operations and tracks provisioning jobs. It is not exposed as a public management port. |
| External archive | Intended snapshot repository for older data. It requires an actual mounted, verified external destination. |

## Company isolation

A company such as `acme` maps to a space `acme`, policy `mssp-acme`, and namespace `acme`. Its roles target patterns such as `logs-*-acme` and `metrics-*-acme`. The namespace is an exact terminal identifier. Appending a wildcard after it would risk matching another company's similarly named namespace.

Spaces organize saved objects and **Elasticsearch privileges enforce data access**. A dashboard filter or a hidden menu is not a security boundary. The controller must independently authorize the company on each request, and rule execution identities must remain limited to that company's resources.

Customers are not granted access to the shared Fleet administration interface or a shared cross-company alert view. Trusted MSSP operators have cross-company responsibilities. Shared infrastructure still has a shared failure domain and resource contention. Logical isolation is not a dedicated cluster per customer.

## Operating model

| Account | Intended scope |
| --- | --- |
| Platform administrator | Company lifecycle, accounts, platform configuration, and all-company administration. |
| MSSP operator | Authorized monitoring, investigation, source onboarding, and agent operations across companies. |
| Customer | Read-only access to the assigned company's dashboards and security visibility. |

Company onboarding progresses through resources, system integration, dashboard preparation, and detection rules before reaching `ready`. A failed job retains its stage and error for controlled recovery. Creating an account or enrolling an agent is not a substitute for completing company provisioning.

Agent enrollment uses a company-policy-bound enrollment token. The installer prompts for the token. Possession of the correct token is what permits enrollment. Tokens must be protected, and issuing a new token does not automatically revoke older tokens.

Integration onboarding uses approved templates with company policy/namespace assignment enforced by the application. A complete self-service catalog for every vendor is not claimed. Additional cloud, firewall, MDM, and network-traffic sources require reviewed mappings, credentials, collectors, and ingestion tests.

## Detection engineering

The onboarding workflow installs the prebuilt rule library and enables a limited company-scoped baseline.

- Repeated Windows failed logons.
- Repeated Linux authentication failures.
- Windows audit-log clearing.

A rule being installed or enabled does not prove it detects real activity. Relevant integrations, fields, event generation, rule scheduling, API-key scope, and resulting alerts all require validation. Additional prebuilt rules should be selected and tuned for the customer's actual sources and license.

## Retention and recovery

The business target is one year of searchable data followed by three months in an external archive that must be restored before searching. Archive completion must be verified before removing the live copy.

The current archive implementation tracks aging of non-write indices. Index age and rollover timing can extend actual event retention beyond fifteen months. An exact event-level deletion deadline is not established. External archive capacity and restore performance must be measured with representative ingestion.

## Company lifecycle

Suspension restricts managed customer access and revokes enrollment credentials while keeping stored data. It does not automatically stop agents collecting or rules running. Reactivation does not resurrect revoked tokens.

Permanent removal is a separate administrator workflow with a resource preview and explicit company confirmation. It targets owned resources and stops on ownership conflicts. Exports, external backups, and source-device files are outside that operation. A failed deletion can leave partially removed resources.

## Evidence and acceptance

The following results describe lab work. The demo images above illustrate workflows only.

- The lab operator reported passing checks for Elasticsearch, Kibana, Fleet Server, the console, and its authenticated bridge.
- The lab operator reported that two test companies reached `ready / complete`.
- Local automated tests cover selected controller, provisioning, lifecycle, and interface behavior.
- Customer login, negative cross-company API tests, real endpoint enrollment, alert generation, and external snapshot restore remain deployment acceptance activities unless separately recorded.

Do not apply the original lab's rule counts or test totals to the current release. Single-node operation does not provide high availability. A Basic-license design does not promise paid Elastic capabilities.

## Documentation

- [Project evolution](docs/PROJECT_EVOLUTION.md)
- [Documentation roadmap](docs/ROADMAP.md)

## Scope and attribution

The original lab used a shared customer alert view. The current design assigns each customer a separate space and limits access through roles. The deployment bundle, infrastructure details and operational records stay outside this repository.

Elasticsearch, Kibana, Elastic Agent and integration content retain their respective licenses. This independent project has no official affiliation with Elastic.

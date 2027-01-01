# Elastic MSSP

**Security monitoring for multiple companies, in one analyst workspace.**

An analyst receives two alerts five minutes apart. One flags repeated login failures. The other reports a sign-in from an unusual location. Are they connected? Before the analyst can answer, they need to know which company is affected, whether both alerts concern the same account, and whether the relevant devices are still reporting.

Elastic MSSP brings those questions into a shared security console. It is designed for a **managed security service provider (MSSP)**, a team that monitors several organizations while keeping each customer’s view focused on its own environment.

[The console](#the-console) · [Company boundaries](#company-boundaries) · [How alerts emerge](#how-alerts-emerge) · [Investigation example](#investigation-example) · [Project progress](#project-progress)

## The console

The company selector sets the context for the investigation. The queue below it shows the time, detection rule, severity and status of each alert. Severity helps the team prioritize work. Status shows which alerts still need attention.

[![Demo console for Northstar Labs showing five alerts with different priorities and investigation states](images/overview.png)](images/overview.png)

*All images use synthetic data from an offline demo. Company names, devices and events are fictional. Select an image to see it at full size.*

## Company boundaries

Two customers can both have a device called “web-01” and see the same type of alert on the same day. A hostname alone cannot tell an analyst which organization owns the event. Elastic MSSP carries company context through collection, analysis and reporting.

```mermaid
flowchart TB
    SOC["Authorized security team"] --> HUB["MSSP console"]
    HUB --> A["Company A workspace"]
    HUB --> B["Company B workspace"]
    A --> AA["A · Alerts and dashboards"]
    B --> BB["B · Alerts and dashboards"]
    CA["Customer A"] --> AA
    CB["Customer B"] --> BB
    classDef shared fill:#14263d,color:#ffffff,stroke:#65d6cc
    classDef first fill:#dcf8f1,color:#103e38,stroke:#159783
    classDef second fill:#e5edff,color:#1b355d,stroke:#5679bf
    class SOC,HUB shared
    class A,AA,CA first
    class B,BB,CB second
```

*The diagram shows intended access. Each color follows a company’s information from its workspace to its customer view.*

The project uses **Kibana spaces** to organize dashboards and investigations. **Elasticsearch permissions** determine which records an account can read. These controls serve different purposes. A customer who opens a saved link still needs permission to read the data behind it.

| Who uses the platform? | What they need to know | What the console brings together |
| --- | --- | --- |
| Security analyst | Which alerts deserve attention now? | Company context, severity, investigation status and device activity |
| Customer | What is happening in our environment? | A focused view of the company’s dashboards and security alerts |
| Service administrator | Which companies are ready for monitoring? | Onboarding progress, assigned users and collection coverage |

## How alerts emerge

A security information and event management (SIEM) system collects records from different sources so analysts can search them together. A single failed login is an **event**. A pattern of failures that matches a detection rule can produce an **alert**. An analyst then decides whether the evidence supports an incident.

```mermaid
flowchart LR
    A["Endpoint events"] --> C["Company event stream"]
    B["Application logs"] --> C
    C --> D["Detection rule"]
    D -->|Pattern matches| E["Alert queue"]
    E --> F["Analyst review"]
    C -->|Supporting evidence| F
    style C fill:#14263d,color:#fff,stroke:#65d6cc
    style E fill:#fff1cc,color:#604000,stroke:#db9e22
    style F fill:#dcf8f1,color:#103e38,stroke:#159783
```

The project includes baseline detections for repeated Windows sign-in failures, repeated Linux authentication failures and Windows security log clearing. The demo queue also includes illustrative scenarios beyond that baseline.

### What makes an alert trustworthy?

An empty queue can mean a quiet day, a disconnected endpoint or a missing data source. The console gives the analyst two additional views to help distinguish those possibilities.

#### Endpoint activity

[![Six demo endpoints with last contact times and one agent updating](images/agents.png)](images/agents.png)

Five agents report a healthy state and one is updating. Recent contact tells the analyst that an agent has communicated with the management service. Whether the expected security events arrived is a separate question.

#### Data sources

[![Synthetic inventory showing enabled System, Windows, Nginx and Linux integrations](images/sources.png)](images/sources.png)

The integration inventory shows which sources the company expects to collect. For a sign-in investigation, authentication records may explain who tried to log in. Web access logs can add context about what happened next. An enabled integration alone cannot confirm that the relevant records arrived.

## Investigation example

In the fictional Northstar Labs queue above, repeated login failures appear at **09:43 UTC**. An unusual sign-in follows at **09:48 UTC**. The timing gives the analyst a lead, but the queue alone cannot establish a connection.

```mermaid
flowchart TD
    T["Two alerts five minutes apart"] --> Q{"Same company and account?"}
    Q -->|Different accounts| S["Review each alert separately"]
    Q -->|Same account| R{"Do the records support a link?"}
    R -->|Missing records| G["Flag the evidence gap"]
    R -->|Supporting evidence| I["Escalate for incident review"]
    R -->|Unrelated activity| N["Record the separate explanations"]
    style Q fill:#e5edff,color:#1b355d,stroke:#5679bf
    style R fill:#e5edff,color:#1b355d,stroke:#5679bf
    style G fill:#fff1cc,color:#604000,stroke:#db9e22
    style I fill:#dcf8f1,color:#103e38,stroke:#159783
```

*This is an example of analyst reasoning. The console does not automatically declare an incident from these two alerts.*

A useful customer update separates what happened from what remains uncertain. For this example, an analyst might write the following.

> We observed repeated failed sign-ins followed by a sign-in alert five minutes later. We are checking whether both involved the same account. The available evidence does not yet establish account compromise.

## Project progress

The project began as an Elastic lab for collecting events and exploring detection rules. Adding a second company changed the design question. Could the same team monitor both organizations while keeping their data, dashboards and investigations separate?

| Stage | Design decision | Why it matters |
| --- | --- | --- |
| Collection | Connect endpoint and application events | Give analysts more than one source of evidence |
| Company onboarding | Group each company’s workspace, permissions and collection policy | Make the monitoring model repeatable across customers |
| Daily operations | Show alerts, agents and integrations in the same company context | Help analysts recognize gaps in visibility |
| Customer lifecycle | Distinguish temporary suspension from permanent removal | Keep access decisions separate from decisions about stored records |

**Current status** · The lab operator reported successful onboarding for two test companies. The project remains under validation. Key questions include whether customer accounts stay isolated across every access path, whether real events trigger the expected alerts, and whether archived records can be recovered reliably.

---

Independent project built with Elastic technologies. This repository presents the project through diagrams and simulated examples.

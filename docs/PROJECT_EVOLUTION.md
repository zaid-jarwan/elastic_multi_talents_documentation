# Project evolution

## 1. Establish the monitoring foundation

The first lab brought together Elasticsearch, Kibana, Fleet, endpoint collection, and the Elastic detection library. It provided practical experience with source onboarding, event search, saved objects, and rule execution. Its historical screenshots and evidence remain useful as records of that specific environment.

## 2. Define the company boundary

The next design decision was to keep one shared cluster while separating company namespaces and privileges. A company owns a Kibana space and Fleet agent policy. Roles bind access to its data streams and alert resources. Spaces alone cannot prevent direct Elasticsearch API access. The role model must enforce the same boundary.

The earlier shared customer alert area is not part of the current customer model. Cross-company monitoring belongs to the trusted MSSP team.

## 3. Make onboarding repeatable

The MSSP console turns a company request into a durable provisioning job. The sequence creates resources, configures system collection, prepares dashboards, and installs detection content. A company becomes ready only after its steps complete. Recording the failed stage supports diagnosis without treating partial provisioning as a working company.

## 4. Separate operational identities

Platform administrators manage lifecycle and access. Operators perform security work across authorized companies. Customer accounts are explicitly assigned to a company and intended for read-only visibility. Detection execution uses company-scoped identities instead of the global administrator's effective privileges.

## 5. Centralize endpoint management

A single Fleet Server provides the enrollment service. Each company's token is tied to its policy, and each policy defines the company namespace. The token is a credential, not merely a label. Users must handle it confidentially and verify the enrolled agent's actual policy and resulting data streams.

## 6. Introduce a usable management surface

Company and user management, agent enrollment, approved integration templates, operational status, and archive workflows belong to distinct console sections. The goal is to reduce repeated manual configuration while retaining explicit company selection and backend authorization.

## 7. Build the operational lifecycle

Suspension and permanent deletion serve different purposes. Suspension preserves data. Deletion inventories ownership and requires deliberate confirmation. Upgrade and recovery workflows preserve local identity and secrets rather than regenerating them on every deployment.

## 8. Validate the whole service

Availability, provisioning completion, isolation, ingestion, detection, and restoration are separate outcomes. The lab has reported service readiness and two completed company jobs. Production acceptance still requires evidence from actual customer-role sessions, endpoints, searches, generated alerts, and restored archives.

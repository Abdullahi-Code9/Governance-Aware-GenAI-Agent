# Architecture & Workflow: Intelligent Data Governance

This document outlines the technical architecture and automated workflows that enable the **Intelligent Data Governance Specialist** to find, verify, and recommend data assets based on strict metadata constraints.

## High-Level Architecture

The project implements a "Governance-Aware" GenAI stack, where large language models are grounded by structured metadata stored in **Google Cloud Dataplex (Knowledge Catalog)**.

```mermaid
graph TD
    subgraph Infrastructure [Infrastructure & Data]
        TF[Terraform] --> BQ[BigQuery Tables]
        TF --> AT[Dataplex Aspect Type]
    end

    subgraph Governance [Governance Pipeline]
        GP[generate_payloads.sh] --> PL[YAML Payloads]
        PL --> AG[apply_governance.sh]
        AG --> DC[Dataplex Catalog]
    end

    subgraph Intelligence [AI Agent Layer]
        DC --> MCP[MCP Server / Dataplex Tools]
        MCP --> GA[Gemini Agent]
        GA --> US[User Request]
    end
```

### Core Components

| Component | Description |
| :--- | :--- |
| **Terraform** | Provisions the BQ infrastructure and the `official-data-product-spec` Aspect Type, which acts as the governance schema. |
| **Aspect Payloads** | YAML files that define the "governance state" (Tier, Certification, Confidentiality) for specific data products. |
| **Governance Scripts** | Automate the process of tagging BigQuery tables in Dataplex with the defined metadata aspects. |
| **MCP Server** | A Python backend (using ADK) that exposes Dataplex search and lookup tools to Gemini. |
| **Gemini Agent** | An intelligent agent programmed with a strict discovery algorithm to interpret metadata and recommend data. |

---

## Governance Lifecycle Workflow

The project follows a lifecycle of **Define -> Apply -> Discover**:

### 1. Definition (Infrastructure)
The governance schema is defined in `terraform/main.tf` as a Dataplex `Aspect Type`. This schema includes:
*   **product_tier**: Enum (GOLD_CRITICAL, SILVER_STANDARD, BRONZE_ADHOC)
*   **usage_scope**: Enum (INTERNAL_ONLY, EXTERNAL_READY)
*   **is_certified**: Boolean (Official Stamp)

### 2. Application (Pipeline)
The `apply_governance.sh` script simulates a CI/CD pipeline. It:
1.  Reads the YAML payloads from `aspect_payloads/`.
2.  Calls the `gcloud dataplex entries update` command.
3.  Attaches the metadata aspects to the corresponding BigQuery table entries in the Knowledge Catalog.

### 3. Discovery (Intelligence)
When a user asks for data (e.g., "Show me certified finance data"), the agent executes the **Governance Algorithm**:

*   **Phase 1: Metadata Discovery**: The agent uses `search_aspect_types` to read the schema of `official-data-product-spec`. It learns that "Certified" means `is_certified=true`.
*   **Phase 2: Precise Search**: The agent constructs a Dataplex search query:
    `project.location.official-data-product-spec.is_certified=true`.
*   **Phase 3: Verification**: The agent calls `lookup_entry` for the top results to confirm the metadata values before responding to the user, preventing hallucinations.

---

## AI Agent Design (Multi-Agent Workflow)

The `mcp_server/agent.py` implements a multi-agent orchestration pattern using the **Agent Development Kit (ADK)**:

1.  **Greeter Agent**: Analyzes the user's intent and kicks off the governance workflow.
2.  **Governance Researcher**: A specialized agent that holds the `GEMINI.md` instructions and possesses the `search_entries` and `lookup_entry` tools.
3.  **Compliance Formatter**: Formats the final recommendation into the required "I analyzed the metadata schema..." structure.

## Deployment & Setup

To replicate this environment:
1.  **Deploy Infra**: `terraform apply` to create the BQ tables and Aspect Type.
2.  **Tag Assets**: Run `./apply_governance.sh` to populate the catalog.
3.  **Start Agent**: Configure the `mcp_server` and run the Gemini CLI to interact with the governance specialist.

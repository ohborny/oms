# UCI Concepts Architecture Diagram

This reference summarizes how **System**, **Subsystem**, **Component**, **Capability**, and **Service** relate in the Universal Command and Control Interface (UCI) and Open Mission Systems (OMS) model. It is derived from the OMS Standard v2.5 Definition and Documentation (D&D) in this repository.

> **Note:** The UCI XSD message schema (OAC-STD-002) lives in the separate [UCI repository](https://github.com/modular-af/UCI). This document explains concepts as OMS defines and uses them; see that repository for full message type definitions.

## Overview

These five concepts appear in two complementary views:

| View | What it describes |
|------|-------------------|
| **Structural (OMS)** | How Mission Packages are composed from deployable Architecture Elements |
| **Runtime identity (CAL/UCI)** | How a connecting Service discovers UUIDs for itself and related entities |

A **Service** is the CAL connection anchor: when software initializes a Critical Abstraction Layer (CAL) connection, the platform returns an **Identifiers Object** mapping the Service to its System, optional Subsystem, named Components, and named Capabilities.

---

## Diagram 1: Structural composition (OMS)

An **OMS Mission Package** is the highest-level OMS construct. It consists of a **Platform** (infrastructure), **Subsystems** (hardware + software), **Services** (software only), and **Isolators** (boundary Services). **Components** are internal parts of Subsystems or Services. **Capabilities** are mission functions provided by Subsystems and Services—not by the Platform.

```mermaid
flowchart TB
  subgraph missionPackage [Mission Package - highest OMS construct]
    PL[Platform]
    SS[Subsystem]
    SV[Service]
    ISO[Isolator]
  end

  subgraph platformInternals [Platform provides infrastructure not Capabilities]
    ASB[Abstract Service Bus]
    CAL[CAL Implementation]
    OCE[Open Computing Environment]
    PL --> ASB
    PL --> CAL
    PL --> OCE
  end

  PL --- platformInternals

  SS -->|contains| CompSS["Components (HW + SW)"]
  SV -->|contains| CompSV["Components (SW only)"]
  SS -->|provides| CapSS[Capabilities]
  SV -->|provides| CapSV[Capabilities]
  SS -.->|may host| SV
  PL -.->|may host Services on OCE| SV

  SS -->|OMS Data Exchanges via| ASB
  SV -->|OMS Data Exchanges via| ASB
  ISO -->|OMS Data Exchanges via| ASB
```

**Key rules:**

- **Subsystem** — One or more hardware and software components; provides Capabilities; documented with a Service Contract and Subsystem Description Document (SDD).
- **Service** — One or more software components only; provides Capabilities; documented with a Service Contract. May run inside a Subsystem, on the Platform OCE, or in Other Mission Processing.
- **Platform** — Composite infrastructure (ASB, CAL, time/position, storage, OCE). Does **not** provide Capabilities.
- **Capability** — A performable mission action, not a deployable unit. Documented in the Service Contract and exercised via OMS/UCI messaging.

**Related figures in the OMS Standard:** Figure 1.0-2 (Top-Level Reference Architecture), Figure 1.0-3 (Example Implementation) in [02_OMSC-STD-001](../docs_markdown_unofficial/02_OMSC-STD-001_RevM_OMS_Standard_DandD_v2_5.md).

---

## Diagram 2: Runtime identity (CAL Identifiers Object)

When a Service connects to CAL, the platform supplies UUIDs that identify the **System**, the **Service**, an optional parent **Subsystem**, and maps of **Component** and **Capability** names to UUIDs. Applications retrieve these via `getMySystemUUID()`, `getMyServiceUUID()`, `getMySubsystemUUID()`, `getMyComponentUUID(name)`, and `getMyCapabilityUUID(name)` (see CAL API specifications).

```mermaid
flowchart TB
  InitService["Initializing Service (CAL client)"]

  subgraph identifiers [Identifiers Object - from CAL INFO handshake]
    Sys["system (required UUID)"]
    Svc["service (required UUID)"]
    Sub["subsystem (optional UUID)"]
    Comps["components (optional map: name → UUID)"]
    Caps["capabilities (optional map: name → UUID)"]
  end

  SysLabel["system_label (human-readable)"]

  InitService -->|connect| identifiers
  InitService --> SysLabel

  Sys --> Svc
  Svc --> Sub
  Svc --> Comps
  Svc --> Caps
```

| Field | Required? | Description |
|-------|-----------|-------------|
| `system` | Yes | System UUID (RFC 4122) for the platform instance associated with the initializing Service |
| `service` | Yes | Service UUID for the initializing Service |
| `subsystem` | No | Subsystem UUID when the Service is associated with a Subsystem |
| `components` | No | Named internal Components and their UUIDs |
| `capabilities` | No | Named Capabilities and their UUIDs |

**Requirement:** CAL implementations shall provide a mechanism to retrieve UUIDs for the System, Service, Subsystem, Components, and Capabilities associated with the initializing Service (CERT CAL-005203).

**Sources:** [20_OMSC-SPC-013](../docs_markdown_unofficial/20_OMSC-SPC-013_RevB_LanguageAgnostic_CAL_Specification_DandD_v2_5.md) Table 5.1-6, [04_OMSC-SPC-001](../docs_markdown_unofficial/04_OMSC-SPC-001_RevL_CAL_Specification_DandD_v2_5.md), [06_OMSC-SPC-008](../docs_markdown_unofficial/06_OMSC-SPC-008_RevK_CxxCALSpec_DandD_v2_5.md).

---

## Diagram 3: Data exchange path

OMS Messaging uses a publish/subscribe model. Subsystems, Services, and Isolators publish and subscribe to **topics** through CAL; CAL abstracts source and destination so applications focus on **UCI messages** (OMS Messages), not peer addressing.

```mermaid
flowchart LR
  subgraph providers [Capability providers]
    SS[Subsystem]
    SV[Service]
  end

  subgraph consumers [Capability consumers]
    App[Mission application]
  end

  CAL[CAL API]
  ASB[Abstract Service Bus]
  PL[Platform]

  SS --> CAL
  SV --> CAL
  App --> CAL
  CAL <--> ASB
  ASB <--> PL
  PL <--> ASB
  ASB <--> CAL
```

All OMS Messaging between Architecture Elements flows through the Platform ASB. External systems connect at the Mission Package boundary via **Isolators**, which may advertise external functionality as OMS Capabilities.

---

## Concept definitions

### System

In CAL/UCI identity terms, **System** is the platform instance on which the initializing Service runs—not a separate OMS Architecture Element. It is identified by a **System UUID** and **system_label** returned at CAL connection. In mission documentation, “OMS system” often refers to the Mission Package instance as a whole, which is distinct from the larger **weapon system** into which OMS integrates.

### Subsystem

An **OMS Subsystem** is an Architecture Element and Unit of Replaceability (UoR) comprised of one or more hardware and software **Components**. It provides mission functions and/or **Capabilities**, accessed per a Service Contract and Subsystem Description Document.

### Service

An **OMS Service** is an Architecture Element and UoR comprised of software **Components** only. It provides mission functions and/or **Capabilities**, accessed per a Service Contract. Services may be hosted inside a Subsystem or integrated directly with the Platform (for example on the OCE).

### Component

A **Component** is an internal constituent of a Subsystem (hardware and software) or Service (software). At runtime, named Components receive UUIDs in the CAL `components` map. Installation and health may be reported with UCI **`ComponentState`** messages.

### Capability

A **Capability** is a performable action useful for mission accomplishment—not a deployable module. Capabilities are typically tasked, discovered, commanded, or combined via OMS Messaging. Each Capability is documented in a Service Contract (for example using `[CapabilityName]Capability`, `[CapabilityName]CapabilityStatus`, and related command messages).

---

## Terminology disambiguation

| Term | Meaning |
|------|---------|
| **Capability** | Runtime mission function with a UUID and UCI message set |
| **Service Capability** | Compliance taxonomy: a *class* of Services (e.g. “task management Service Capability”), not one specific Capability instance |
| **Component** | Architecture/runtime part inside a Subsystem or Service |
| **Schema Component** | XSD construct in CAL language specifications—not the architecture concept |

Official spelling is **Subsystem** (not sub-system). UCI messages use the `uci:` XML namespace in OMS documentation.

---

## Messaging by level

OMS Messages are UCI XSD messages exchanged through CAL. Status and command messages align roughly with structural levels:

| Level | Example UCI / OMS message patterns |
|-------|-------------------------------------|
| **Service** | `ServiceStatus`, `ServiceStatusDataRequest`, `ServiceLifecycleCommand` |
| **Subsystem** | `SubsystemStatus`, `SubsystemStateCommand`, `SubsystemBIT_Status` |
| **Component** | `ComponentState` |
| **Capability** | `[Name]Capability`, `[Name]CapabilityStatus`, `*CapabilitySettingsCommand` |

Capability-specific message names are defined per Capability in the Service Contract.

---

## Source references

| Topic | Document |
|-------|----------|
| Glossary definitions | [03_OMSC-STD-002 Abbreviations and Glossary](../docs_markdown_unofficial/03_OMSC-STD-002_RevM_AbbreviationsAndGlossary_DandD_v2_5.md) |
| Reference architecture | [02_OMSC-STD-001 OMS Standard](../docs_markdown_unofficial/02_OMSC-STD-001_RevM_OMS_Standard_DandD_v2_5.md) |
| CAL requirements | [04_OMSC-SPC-001 CAL Specification](../docs_markdown_unofficial/04_OMSC-SPC-001_RevL_CAL_Specification_DandD_v2_5.md) |
| Identifiers Object | [20_OMSC-SPC-013 Language-Agnostic CAL](../docs_markdown_unofficial/20_OMSC-SPC-013_RevB_LanguageAgnostic_CAL_Specification_DandD_v2_5.md) |
| CAL API (C++) | [06_OMSC-SPC-008 C++ CAL Spec](../docs_markdown_unofficial/06_OMSC-SPC-008_RevK_CxxCALSpec_DandD_v2_5.md) |
| Service Contract template | [14_OMSC-TMP-003 Service Contract Template](../docs_markdown_unofficial/14_1_OMSC-TMP-003_RevM_ServiceContractTemplate_DandD_v2_5.md) |
| UCI schema (external) | [github.com/modular-af/UCI](https://github.com/modular-af/UCI) |

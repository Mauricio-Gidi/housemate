# HouseMate

**A Java smart-home simulator that reacts to events and controls access to devices.**

HouseMate models homes, rooms, people, sensors, and appliances. When a simulated sensor reports a change, the system can respond automatically. When someone requests an action, it checks whether that person has permission to perform it.

I built HouseMate to explore how several parts of a Java application work together: state management, event processing, automated commands, and access control. **It is a simulation:** no physical devices, real emergency services, or biometric systems are involved.

[See what it does](#what-it-does) · [Run the short demo](#try-it-yourself) · [Understand the design](#how-it-works) · [Explore the implementation](#explore-the-code)

## What it does

### 1. Responds to a simulated fire

A kitchen smoke detector changes to *fire* mode. HouseMate queues a response that:

- Records a **simulated** emergency call.
- Turns on lights in the affected home.
- Sends evacuation warnings through simulated voice assistants.

The response depends on the rooms and occupants configured in the simulation. It illustrates **event-driven automation**: the sensor reports a change, while the controller decides how to respond.

### 2. Enforces access permissions

A user has a read-only role limited to **Home 1**.

| Request | Result |
| --- | --- |
| View the kitchen in Home 1 | **Allowed** |
| View the kitchen in Home 2 | **Denied** |
| Control a light without permission | **Denied** |

This illustrates **resource-scoped authorization**: access depends on both the requested action and the target resource.

Both examples run in the [short, self-contained demo](examples/quick-demo.txt). For a guided explanation and representative output, see the [engineering notes](docs/engineering-notes.md#two-verified-examples).

## How it works

HouseMate brings together four components in one Java application:

```mermaid
flowchart TB
    Input["Scenario and simulated events"] --> Model["Model Service"]
    Model <-->|"Store and query relationships"| Graph["Knowledge Graph"]
    Model -->|"Publish events"| Controller["Controller Service"]
    Controller -->|"Request actions"| Model
    Model -->|"Check permissions"| Access["Entitlement Service"]
    Controller -->|"Authenticate simulated voice commands"| Access
```

| Component | Responsibility |
| --- | --- |
| **Knowledge Graph** | Stores relationships between entities and supports queries. |
| **Model Service** | Manages homes, devices, occupants, and state changes. |
| **Controller Service** | Reacts to events and executes commands through a queue. |
| **Entitlement Service** | Authenticates users and checks roles, permissions, and resource scope. |

These are cooperating components, **not separately deployed network services**. The [engineering notes](docs/engineering-notes.md) explain their interactions, design patterns, and trade-offs in more detail.

## Try it yourself

**Requirements:** JDK 17 or newer. No external Java libraries or build tools are required. Verified with OpenJDK 21.

In **Windows PowerShell 5.1**, from a directory where you want to download the project:

```powershell
git clone https://github.com/Mauricio-Gidi/housemate.git
Set-Location .\housemate
New-Item -ItemType Directory -Force -Path .\build | Out-Null
$sources = @(Get-ChildItem -Path .\cscie97,.\tests -Recurse -File -Filter *.java | ForEach-Object FullName)
javac --release 17 -encoding UTF-8 -d .\build $sources
if ($LASTEXITCODE -ne 0) { throw 'Compilation failed.' }
java -cp .\build cscie97.asn4.housemate.test.TestDriver .\examples\quick-demo.txt
```

<details>
<summary><strong>macOS / Linux commands</strong></summary>

```bash
git clone https://github.com/Mauricio-Gidi/housemate.git
cd housemate
mkdir -p build
find cscie97 tests -name '*.java' -print0 | xargs -0 javac --release 17 -encoding UTF-8 -d build
java -cp build cscie97.asn4.housemate.test.TestDriver examples/quick-demo.txt
```

</details>

The demo prints successful actions and **two expected access-denied messages**; those denials show that access control is working. The commands are simulated, and log timestamps or the order of background messages may vary.

For the much larger original integration scenario, run `housemate3.txt` instead. It includes deliberately invalid requests and other failure cases, so its log is not intended as a clean first-time demonstration.

## Explore the code

| Area | Start here |
| --- | --- |
| Knowledge Graph | [`cscie97/asn1/knowledge/engine/`](cscie97/asn1/knowledge/engine/) |
| Domain model and event publication | [`cscie97/asn4/housemate/model/`](cscie97/asn4/housemate/model/) |
| Event controller and command processing | [`cscie97/asn4/housemate/controller/`](cscie97/asn4/housemate/controller/) |
| Authentication and authorization | [`cscie97/asn4/housemate/entitlement/`](cscie97/asn4/housemate/entitlement/) |
| Token lifecycle tests | [`tests/TokenLifecycleTest.java`](tests/TokenLifecycleTest.java) |

**Technical deep dive:** [Engineering notes](docs/engineering-notes.md) · [Original UML diagrams](docs/diagrams/) · [Entitlement Service design report (PDF)](HouseMateEntitlementService_DesignDocument.pdf) · [Results report (PDF)](HouseMateEntitlementService_ResultsDocument.pdf)

## Verification and limitations

[GitHub Actions](https://github.com/Mauricio-Gidi/housemate/actions) compiles the Java sources for Java 17 and checks the token lifecycle, selected outcomes in the original integration scenario, and the short demo. This is automated **smoke testing**, not a comprehensive test suite.

HouseMate keeps data and sessions in memory. It has no persistent database, network API, or physical-device integration. Simulated voiceprints are strings, not real voice recognition. The original scenario exercises negative cases and may produce `FAIL` or `PARTIAL` command outcomes; a successful process exit does not prove every action succeeded.

## Project context and rights

Created by **Mauricio Gidi** as an individual project for **CSCI E-97: Software Design: Principles, Models, and Patterns**, Harvard Extension School (2026).

I wrote the Java implementation for all four assignments. The Knowledge Graph code followed a course-provided design specification; the other service designs and original project diagrams are my work. The original academic [design](HouseMateEntitlementService_DesignDocument.pdf) and [results](HouseMateEntitlementService_ResultsDocument.pdf) reports are preserved as supporting references.

**Copyright © 2026 Mauricio Gidi. All rights reserved.** Public access is for portfolio and educational review. No permission is granted to reuse, modify, or redistribute the work, except where permitted by applicable law or GitHub's Terms of Service. Contact the author for permission.

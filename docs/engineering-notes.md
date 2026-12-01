# HouseMate — Engineering Notes

This guide is for readers who want to look beyond the [short project overview](../README.md). It connects HouseMate's behaviour to the source code, explains selected design decisions, and points to the original technical documentation.

## Two verified examples

### Simulated fire response

The short demo defines a home, a resident, two rooms, lights, voice assistants, and a smoke detector. It places the resident in the kitchen, then reports a fire:

```text
set sensor home1:kitchen:camera status occupantdetected value alex
set sensor home1:kitchen:smoke_detector status mode value fire
```

The Model publishes the change. The Controller selects `FireModeCommand`, places it on its command queue, and runs it through the background worker. The command records a **simulated** emergency call, switches on lights, and uses mock voice assistants to announce evacuation warnings.

Representative output from the tested demo (timestamps omitted):

```text
SIMULATED 911 call: fire in home1:kitchen
FireModeCommand: Set light home1:kitchen:kitchen_light power=on
Ava (kitchen): Fire in kitchen; please leave the house immediately. Exit through a window if safe.
FireModeCommand: Command executed successfully
```

These are simulated outcomes, not connections to emergency services or physical devices. The controller uses the configured home and occupant information to determine the response.

**Read the implementation:** [Controller event rules](../cscie97/asn4/housemate/controller/HouseMateControllerService.java) and [FireModeCommand](../cscie97/asn4/housemate/controller/command/FireModeCommand.java).

### Resource-scoped access control

The demo also creates a user with a `view_status` permission inherited through a role that is limited to **Home 1**. The same authenticated user makes these requests:

```text
check_access, auth_token, view_status, home1:kitchen
check_access, auth_token, view_status, home2:kitchen
check_access, auth_token, control_light, home1:kitchen:kitchen_light
```

The first request succeeds. The second is denied because it targets Home 2. The third is denied because the role does not grant control of lights, even in Home 1.

```text
true
Access denied: view_status on home2:kitchen
Access denied: control_light on home1:kitchen:kitchen_light
```

The two denials are **expected results**, not unexpected failures. The demo uses local example credentials; it does not expose a real account or connect to any external authentication system.

**Read the implementation:** [Entitlement Service](../cscie97/asn4/housemate/entitlement/EntitlementServiceImp.java) and [AccessVisitor](../cscie97/asn4/housemate/entitlement/AccessVisitor.java). See the [original authorization-flow diagram](diagrams/Access%20Authorization%20Flow.jpg) for a more detailed view.

## Architecture and responsibilities

HouseMate runs as a single Java program. The main components are distinct classes and packages, **not separate processes or microservices**.

| Component | Relevant code | Design responsibility |
| --- | --- | --- |
| Knowledge Graph | [`cscie97/asn1/knowledge/engine/`](../cscie97/asn1/knowledge/engine/) | Stores and queries subject–predicate–object relationships. |
| Model Service | [`HousemateModelService.java`](../cscie97/asn4/housemate/model/HousemateModelService.java) | Manages the domain model, state, events, and protected operations. |
| Controller Service | [`HouseMateControllerService.java`](../cscie97/asn4/housemate/controller/HouseMateControllerService.java) | Maps simulated events to commands and processes a background queue. |
| Entitlement Service | [`EntitlementServiceImp.java`](../cscie97/asn4/housemate/entitlement/EntitlementServiceImp.java) | Manages credentials, roles, resources, tokens, and access checks. |

The [test driver](../cscie97/asn4/housemate/test/TestDriver.java) constructs and connects these parts, registers the controller as a model observer, runs a script, and shuts down the controller. The original [class diagram](diagrams/Class%20Diagram.jpg) contains more detail than the overview diagram in the README.

## Design choices and trade-offs

| Pattern or decision | Why it is used | Trade-off or boundary |
| --- | --- | --- |
| **Observer** | The Model publishes state-change events without embedding all automated reactions in device classes. | Changes to event vocabulary must be handled consistently. |
| **Command** | The Controller packages responses as actions that can be queued and executed by a worker. | A command can fail independently; outcomes need logging and review. |
| **Composite** | Roles may contain other entitlements, supporting reusable permission sets. | Cycles must be rejected to prevent invalid role relationships. |
| **Visitor** | Authorization and inventory traverse entitlement structures through separate operations. | Adding entitlement types can require changes to visitor implementations. |
| **Abstract Factory** | Entitlement objects are created through a common factory interface. | Adds some structure and boilerplate to a small simulator. |
| **Singleton / in-memory state** | Makes services easy to share within one program. | Limits test isolation; state is not persisted between runs. |

Passwords use salted PBKDF2-HMAC-SHA256 hashes. Sessions use opaque token identifiers that can expire from inactivity or be invalidated on logout. **The system remains an educational simulation, not a production identity service.** In particular, mock voiceprint strings are not biometric authentication.

For the original assignment's detailed requirements and UML diagrams, see the [Entitlement Service design report](../HouseMateEntitlementService_DesignDocument.pdf). Its [results report](../HouseMateEntitlementService_ResultsDocument.pdf) discusses implementation decisions, tests, limitations, and reflection.

## How to verify the work

The repository includes three useful ways to explore its behaviour:

1. **Short demo** — [`examples/quick-demo.txt`](../examples/quick-demo.txt) demonstrates the two scenarios above with limited output. Two access-denied messages are intentional.
2. **Original integration script** — [`housemate3.txt`](../housemate3.txt) exercises a much broader set of commands and negative cases. Its saved output is in [`tests/results.txt`](../tests/results.txt).
3. **Token lifecycle test** — [`tests/TokenLifecycleTest.java`](../tests/TokenLifecycleTest.java) checks refresh, expiration, new-session access, and logout invalidation; recorded results are in [`tests/tokenlifecycle_results.txt`](../tests/tokenlifecycle_results.txt).

The [GitHub Actions workflow](../.github/workflows/java.yml) compiles all Java sources for Java 17 and checks selected outcomes from these runs. The full integration driver records certain errors without returning a nonzero process exit code, so the workflow also examines expected output. **These checks are smoke tests, not proof of complete correctness.**

The original academic reports and diagrams are intentionally preserved rather than rewritten as if they were independent production specifications. The Knowledge Graph implementation was written by Mauricio Gidi from a course-provided design specification; the Java implementations of the other HouseMate components and the original HouseMate service designs were also his work.

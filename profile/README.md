# CentralInfraCore

CentralInfraCore (CIC) is a research and development project on evidence-carrying infrastructure execution.
This page keeps two things apart: **what has been measured** and **what is intended**.

> **Not production ready.** Nothing on this page is a production acceptance, a security certification or an invitation to
> run CIC against real infrastructure. Trust in the measurement below is synthetic. It has not yet been reproduced by anyone
> outside the developers.

## Measured state (as of 2026-12-05)

An integrated observation and semantic evaluation proof chain over two published network schemas (`NetworkSpace`,
`NetworkSpaceOracleCloud`) was accepted by a standalone verifier without network access.

| Claim | Evidence |
|---|---|
| Four evidence packages (each schema: a `CONFORMANT` and a `DRIFT` case) reach `full_acceptance = ACCEPTED` with all 12 mandatory claims established (verifier version 10) | [stored packages and digests](https://github.com/CentralInfraCore/cic-factory/tree/b5617c054f6da456aedfc67cd0c39fdd96b1772d/docs/poc-baseline-2026-12-05), [milestone record](https://github.com/CentralInfraCore/cic-factory/blob/a3f3d14a22d3d0de309596ebcf9e4658e103f997/docs/milestones/2026-12-05-full-acceptance.yaml) (unsigned) |
| The packages come from a CI run on `CIC_Relay@c823610` | [run 47512320321](https://github.com/CentralInfraCore/CIC_Relay/actions/runs/47512320321) (its artifact expires 2027-03-05; the packages are kept in the baseline directory) |
| The developers re-ran it from fresh public clones; the locally built verifier and two modules were byte-identical to the CI ones | [`evidence/reproduction-local.txt`](https://github.com/CentralInfraCore/cic-factory/blob/b5617c054f6da456aedfc67cd0c39fdd96b1772d/docs/poc-baseline-2026-12-05/evidence/reproduction-local.txt): **developer reproduction, on the development machine** |
| Each stored package is refused after a one-byte change of a grammar file, and when the published primitive release is placed under the synthetic trust | same file |

### Pinned components

These are commits, not releases: none of them carries a tag in its repository. `main`, `devel` and release tags differ.

| Repository | Commit | Role in the measurement | Branch containing it (2026-12-05) |
|---|---|---|---|
| [CIC_Relay](https://github.com/CentralInfraCore/CIC_Relay/tree/c823610fde198107c350ee094e94859bb29671c7) | `c823610` | runtime, binding module, standalone verifier, tests | `main` |
| [cic-primitive-engine](https://github.com/CentralInfraCore/cic-primitive-engine/tree/109d3e2b57b7b21bef3c5e29e2f2335e422b9860) | `109d3e2` | evaluator, built from source | `main` |
| [cic-module-oracle-cloud](https://github.com/CentralInfraCore/cic-module-oracle-cloud/tree/a59e0fc473dbc8073dba64c5ba7caf9bf48d69c3) | `a59e0fc` | provider module (WASM) | **`devel` only**, not on `main` |
| [cic-primitive-forms](https://github.com/CentralInfraCore/cic-primitive-forms/tree/f12801700f4d898d7964ef9cc224ca379ac248c1) | `f128017` | materialiser | `main` |
| [cic-primitives](https://github.com/CentralInfraCore/cic-primitives/tree/73ae4692f0680a316d367179ce057195a0031688) | `73ae469` | grammar files; the measurement also uses the record of `primitives/@v0.2.1` | **`devel` only**, not on `main` |
| [cic-schema-registry](https://github.com/CentralInfraCore/cic-schema-registry/tree/95601228a471fd1da0ca135a39bced92496b0300) | `9560122` | published network schemas | `main` |

### Limits of the measurement

- **All signatures in the proof chain are synthetic.** Release admission under a real PKI is not established.
- **The cloud provider is a stub** returning simulated OCI responses. No live cloud read, credential or network access.
- Four mapped fields only: `cidr_block`, `secondary_cidr_blocks`, `dns_label`, `tags`. Full schema coverage is not established.
- No active infrastructure change is established.
- `full_acceptance = ACCEPTED` means that the proof is complete, not that the infrastructure conforms.
- The measurement concerns the pinned components on the stated inputs; it does not establish the general correctness of any component.
- The synthetic signer authorization ends on 2027-01-01; after that the release admission claims cannot be established.
- Not established: reproduction by a third party.

The full statement of limits is in the [baseline description](https://github.com/CentralInfraCore/cic-factory/blob/b5617c054f6da456aedfc67cd0c39fdd96b1772d/docs/poc-baseline-2026-12-05/README.md) (Hungarian).

## Reproduce and challenge it

You need Linux x86-64, `git`, `docker`, `python3` 3.11+ and network access; no secret, key or cloud account. The instructions,
including the check of the manifest digest before anything is run, are in the
[external reproduction note](https://github.com/CentralInfraCore/cic-factory/blob/a3f3d14a22d3d0de309596ebcf9e4658e103f997/docs/milestones/2026-12-05-external-reproduction.md) (Hungarian; the commands are
language independent). Objections and failures are as welcome as confirmations.

**Independent external reproduction: pending.** A run by the developers or by the project's CI does not count as one.

An earlier, separate frozen baseline (2026-11-30, a narrower scope) with an English description is in
[cic-demonstrations](https://github.com/CentralInfraCore/cic-demonstrations).

## Vision (design intent)

*The statements in this section describe what the project aims at. They are not measured capabilities.*

CentralInfraCore aims to be a unified infrastructure descriptor system covering the whole lifecycle, from hardware procurement to hybrid cloud environments. Its goal is to create a declarative, object-oriented infrastructure management model offering transparency, modularity, and comprehensive state management with version control.

### Intended features

- **Declarative Description**: Unified YAML-based configuration organized into hierarchical, graph-like structures for infrastructure definition.
- **Modular Architecture**: Implementation details encapsulated in modular components, independently understandable and maintainable.
- **Event-Driven Operations**: Components communicate through event-driven processes and scheduled state queries, enabling dynamic scalability and rapid response.
- **State Management**: Continuous tracking, versioning, and auditability of all changes, ensuring accurate infrastructure representation.

### Infrastructure descriptor object model

The infrastructure descriptor is designed as a directed graph:

- **Core Objects**: Independently meaningful entities with standalone lifecycle management.
- **Submodules**: Objects containing parameter sets, default values, or derived values.
- **Mutually Exclusive Values**: Certain variables exclude each other to maintain consistency (e.g., variable "A" excludes the presence of "B").

### Intended integrations

- **Kubernetes Integration**: Helm Charts via FluxCD, ArgoCD, and Rancher Fleet.
- **Traditional System Integration**: Unified APIs manage non-cloud-native environments.
- **Modular API Layer**: External operators and management tools interface through modular APIs, separating specific implementation details from infrastructure definitions.

### Intended GitOps operating model

- **Central Git Repository**: Version-controlled infrastructure descriptions organized within a clear directory structure.
- **Automated Deployment**: Automated application and validation of state changes driven by Git commits.
- **Continuous Integration (CI) & Continuous Delivery (CD)**: Enhanced testability and rapid iteration, minimizing redundancy.

### Intended use cases

Enterprise environments:

- Operating complex infrastructures (physical, virtualized, Kubernetes).
- Requiring precise version control, auditability, and rapid recovery capabilities.
- Managing hybrid infrastructure with a need for flexibility and modular scalability.

## Additional Information

Contact and Support:

- Project Lead: Gábor Zoltán Sinkó


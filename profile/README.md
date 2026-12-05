<p align="center">
  <img src="https://avatars.githubusercontent.com/u/365317459?s=160" width="96" height="96" alt="Clearance">
</p>

<h1 align="center">Clearance</h1>

<p align="center"><b>Change assurance in the path of every change.</b><br>
Clearance decides whether a change may proceed, and records every decision in a hash-chained evidence chain
that anyone can verify offline.</p>

---

### What it does

- **Gates changes before they land.** Argo CD syncs, GitHub deployments, Terraform plans and AI-agent actions
  ask Clearance first. Each change gets a tier from what it actually changes. Low-risk changes clear by policy.
  High-risk changes wait for the people who own them.
- **Explains every answer.** Every decision carries a stable rule id and a fix hint, so a refusal tells you what
  to change.
- **Proves what happened.** Every decision and outcome goes into one hash-chained record. You can anchor it to a
  witnessed transparency log. Evidence packets for auditors (SOC 2 CC8.1 and CC7.1 first) check out with a
  standalone verifier that never calls Clearance.
- **Watches for what bypassed it.** Kubernetes audit and AWS CloudTrail observers report changes that never asked
  for clearance. A blind window shows up as a gap, never as a clean record.
- **Installs alone.** One static binary, one Helm chart and a Postgres database. It runs on Kubernetes (OpenShift
  support is in progress), with signed images, an SBOM and offline signature verification for disconnected installs.

### Repositories

| | |
| --- | --- |
| [**clearance**](https://github.com/jfillman/clearance) | The open-source core in Go: decision service, deployment gate, evidence chain, providers, Helm charts. Apache-2.0 |
| [**clearance-ui**](https://github.com/jfillman/clearance-ui) | The web UI package and standalone shell, and the base for the Backstage plugin |

The repositories are moving to this organisation. Until they do, the links above point to where development
happens today.

### Status

Clearance is **pre-1.0** and released often. Every release is signed and has a changelog entry. The path to 1.0 is a
stated contract: a published list of what consumers may rely on, a deprecation policy, and stable APIs and
evidence formats.

### Get involved

- Read the [contributing guide](https://github.com/jfillman/clearance/blob/main/CONTRIBUTING.md). Every commit
  is signed off under the DCO.
- Report a vulnerability privately as described in the
  [security policy](https://github.com/jfillman/clearance/blob/main/SECURITY.md), never in a public issue.
- Read the [code of conduct](https://github.com/jfillman/clearance/blob/main/CODE_OF_CONDUCT.md).

<sub>Clearance is part of the <a href="https://hangarplatform.dev">Hangar platform family</a>.</sub>

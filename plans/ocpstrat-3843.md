---
id: TP-OCPSTRAT-3843-HYPERSHIFT-001
version: "1.0"
date: 2026-12-15
title: "Configurable PKI for OpenShift — HyperShift Hosted Control Planes"
jira_issues:
  - key: OCPSTRAT-3843
    role: primary
    url: https://redhat.atlassian.net/browse/OCPSTRAT-3843
  - key: CNTRLPLANE-5255
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5255
  - key: CNTRLPLANE-5256
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5256
  - key: CNTRLPLANE-5257
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5257
  - key: CNTRLPLANE-37
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-37
  - key: CNTRLPLANE-5258
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5258
  - key: CNTRLPLANE-4692
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-4692
  - key: CNTRLPLANE-5268
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5268
  - key: CNTRLPLANE-5269
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5269
  - key: CNTRLPLANE-5277
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5277
  - key: CNTRLPLANE-5278
    url: https://redhat.atlassian.net/browse/CNTRLPLANE-5278
pull_requests:
  - repo: openshift/hypershift
    number: 10594
    url: https://github.com/openshift/hypershift/pull/10594
    role: implementation
  - repo: openshift/hypershift
    number: 10595
    url: https://github.com/openshift/hypershift/pull/10595
    role: implementation
  - repo: openshift/hypershift
    number: 10622
    url: https://github.com/openshift/hypershift/pull/10622
    role: implementation
  - repo: openshift/hypershift
    number: 10625
    url: https://github.com/openshift/hypershift/pull/10625
    role: implementation
status: draft
tags:
  - pki
  - configurable-pki
  - hypershift
  - hosted-control-plane
  - ecdsa
  - ml-dsa
  - feature-gate
  - version-skew
ieee_829: true
author: HyperShift Team
---

**Plan Status:** Draft  
**Feature:** OCPSTRAT-3843 — Configurable PKI for OCP (HyperShift / Hosted Control Planes scope)  
**Component:** HyperShift (`openshift/hypershift`)  
*(OCP Extension — not part of IEEE 829)*

# Test Plan: Configurable PKI for OpenShift — HyperShift Hosted Control Planes

## 1. Test Plan Identifier

**ID:** TP-OCPSTRAT-3843-HYPERSHIFT-001  
**Version:** 1.0  
**Date:** 2026-12-15  
**IEEE 829 Compliance:** This document follows the IEEE 829-2008 Standard for Software and System Test Documentation, adapted for OpenShift Feature Readiness and the `test-results-verification` repository profile.

> **Multi-component scope note:** `OCPSTRAT-3843` spans both standalone OpenShift (tracked under `CNTRLPLANE-4537`) and HyperShift Hosted Control Planes (tracked under `CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, and `CNTRLPLANE-37`). This plan covers **only the HyperShift / Hosted Control Planes portion** in `openshift/hypershift`. Standalone OpenShift operators (`openshift/library-go`, `openshift/cluster-kube-apiserver-operator`, `openshift/cluster-etcd-operator`, `openshift/installer`, `openshift/origin`) require separate component test plans.

### 1.1 Feature Gates *(OCP Extension — not part of IEEE 829)*

| Gate | Lifecycle Phase | Default State | Min Version | Enablement | Current Implementation State |
|---|---|---|---|---|---|
| `ConfigurablePKI` | Alpha / Tech Preview (target GA in `openshift-5.2` per `CNTRLPLANE-5255`) | Off on `Default`; On on `TechPreviewNoUpgrade` | HyperShift control planes `5.2+` (per `CNTRLPLANE-5255`) | Management cluster feature set `TechPreviewNoUpgrade` (all four HyperShift featuregate manifests); planned promotion to `Default` for 5.2 GA | **Merged** in [openshift/hypershift#10594](https://github.com/openshift/hypershift/pull/10594) (`CNTRLPLANE-5268`); API field behind gate in open PR [openshift/hypershift#10595](https://github.com/openshift/hypershift/pull/10595) |
| `ClusterWideCertRotation` | Proposal context only (not yet wired in HyperShift) | Off on `Default` | Upstream `openshift/api` (`pki.openshift.io/v1`) | Not applicable to current HyperShift implementation | Referenced only by unapproved observability proposal ([csrwng gist](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e)) responding to merged [openshift/api#3233](https://github.com/openshift/api/pull/3233) |

---

## 2. Introduction and Objectives

### 2.1 Purpose

This test plan defines the high-level verification strategy and test cases for **Configurable PKI in HyperShift Hosted Control Planes** under `OCPSTRAT-3843` and its HyperShift epic breakdown (`CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, `CNTRLPLANE-37`).

Today, HyperShift generates internally managed hosted control-plane certificates with hardcoded RSA-2048 defaults. Configurable PKI introduces per-`HostedCluster` cryptographic policy (`spec.configuration.pki`, mirrored to `HostedControlPlane.spec.configuration.pki`) covering global defaults, category overrides (signer/CA, serving/server, client), named certificate overrides, and `keyManagement`, while keeping the management cluster's PKI policy isolated from hosted clusters.

### 2.2 Scope

**In scope (HyperShift / HCP):**
- Management-cluster `ConfigurablePKI` feature gate (`CNTRLPLANE-5268`, PR `#10594`, merged) and `ClusterConfiguration.PKI` API on `HostedCluster` and `HostedControlPlane` (`CNTRLPLANE-5269`, PR `#10595`, open).
- Go 1.27 toolchain bump for HyperShift control-plane images and node-side binaries (`CNTRLPLANE-5277`, PR `#10622`, open) to enable native `crypto/mldsa` in `crypto/x509` and `crypto/tls`.
- Algorithm-agile `support/certs` refactor from `*rsa.PrivateKey` to `crypto.Signer` supporting RSA (2048–4096 in 1024-bit increments), ECDSA (P-256, P-384, P-521), and ML-DSA (44/65/87) with mixed issuer/leaf chains (`CNTRLPLANE-5278`, draft PR `#10625`).
- Policy resolution and propagation from HyperShift Operator (HO) to `HostedControlPlane`, Control Plane Operator (CPO) CA and leaf certificate reconciliation, Hosted Cluster Config Operator (HCCO) guest `config.openshift.io` PKI reconciliation, and `hypershift create cluster` CLI flags (`CNTRLPLANE-5255`, `CNTRLPLANE-4692`, `CNTRLPLANE-5256`).
- Control Plane PKI Operator (CPPKIO) break-glass signer alignment (`CNTRLPLANE-5256`, subject to open scope decision in `CNTRLPLANE-5255`).
- Preservation of RSA/RS256 for bound service-account token signing keys and OIDC JWKS (`CNTRLPLANE-5256`, `CNTRLPLANE-5278`).
- Node certificate and trust bundle delivery for new and existing nodes, Replace vs InPlace NodePool behavior, and zero unintended NodePool rollouts on HO/CPO upgrades (`CNTRLPLANE-5257`, `CNTRLPLANE-5255`).
- Day-2 PKI policy changes, CPO root/signer CA rotation with forward-only cross-signing and append-only trust bundles, and bounded old-CA trust pruning (`CNTRLPLANE-37`).
- Version-skew enforcement for pre-5.2 control planes, FIPS behavior, multi-platform validation (AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS, Karpenter/AutoNode), and management-cluster density/performance characterization (`CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `PERFSCALE-6067`).

**Out of scope / Features Not to Be Tested in this plan:**
- Standalone OpenShift Day-1 installer (`openshift/installer`) and standalone operator implementations (`CNTRLPLANE-4537`), except at the HCCO guest-operator interoperability boundary.
- User-provided serving certificates, custom CA bundles, and external `cert-manager` workflows (explicitly excluded by `OCPSTRAT-3843`; verified only as non-interference boundaries in `TC-NEG-002`).
- Certificate lifetimes, custom rotation schedules, and TLS cipher suites / protocol versions (`TLSSecurityProfile`).
- Layered product certificate configuration (`OCPSTRAT-3882`) and dual/multi-algorithm hybrid certificate chains (`HPSTRAT-840`).
- Full manual/guided standalone re-key runbook (`OCPSTRAT-4059`) and automated upgrade-time ML-DSA re-key state machine and upgrade gate (`OCPSTRAT-4060` / `CNTRLPLANE-5258`); tracked for traceability and deferred backlog in Section 10 only, except for verifying that existing HostedClusters perform no unsolicited rotation on upgrade (`TC-UPGRD-001`).
- Unapproved observability API shapes: [csrwng's PKI observability draft](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e) (`ControlPlanePKI` CRD + filtered guest `pki.openshift.io/v1` view) is treated strictly as a design proposal, not an acceptance criterion.

### 2.3 Source Gaps, Discrepancies, and Criteria Assessment

The following source gaps were identified from live Jira (`OCPSTRAT-3843` and linked HyperShift epics) and [openshift/enhancements#2115](https://github.com/openshift/enhancements/pull/2115). No targets or policies have been invented to fill them:

- **ACTION REQUIRED — Release Target & Feature-Gate Lifecycle Discrepancy:** `OCPSTRAT-3843` targets `openshift-5.2` with a `v1alpha1` Tech Preview rollout (`TechPreviewNoUpgrade`) for RSA/ECDSA first and ML-DSA layered separately (`OCPSTRAT-3881`/`OCPSTRAT-3907`), and merged PR `#10594` + open PR `#10595` currently gate `ConfigurablePKI` on `TechPreviewNoUpgrade`. By contrast, HyperShift epics `CNTRLPLANE-5255`–`5257` and `CNTRLPLANE-37` target **`openshift-5.2` GA** with the gate wired directly to `Default` and ML-DSA included. Confirm the authoritative HyperShift 5.2 release contract, gate promotion timing, and whether any backport branch applies (no backport floor is confirmed in Jira; `CNTRLPLANE-5255` restricts honoring the field to `5.2+` control planes).
- **ACTION REQUIRED — Missing OCPSTRAT Template Sections:** `OCPSTRAT-3843` does not contain a structured Deployment Considerations table, Interoperability Considerations prose section, Customer Considerations section, Non-Functional Requirements section, Operational Requirements section, Quality Status table, or Success Criteria (Adoption/Outcomes) section. Platform and interoperability scope in this plan is sourced strictly from `CNTRLPLANE-5255`–`5257`, `CNTRLPLANE-37`, `PERFSCALE-6067`, and `openshift/enhancements#2115`.
- **ACTION REQUIRED — Open Design Decisions:**
  1. Default PKI profile for *newly created* HostedClusters when `spec.configuration.pki` is omitted (`CNTRLPLANE-5255` confirms absent = `Legacy` for existing clusters, leaving new-HC default open).
  2. Whether CPPKIO break-glass customer/SRE certificates follow the HostedCluster PKI policy (`CNTRLPLANE-5255`, `openshift/enhancements#2115`).
  3. Exact supported ML-DSA parameter set(s) (`ML-DSA-87` federal minimum vs `ML-DSA-65`/`44`, pending security confirmation noted in `OCPSTRAT-3881` and `OCPSTRAT-4059`).
  4. Quantitative performance/density thresholds and operator convergence SLI bounds (`PERFSCALE-6067`, `openshift/enhancements#2115`).
  5. Unassigned Jira ownership on `CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, `CNTRLPLANE-5258`, `CNTRLPLANE-4692`, and `OSDOCS-23263`.
- **Criteria Assessment (Tautological / Non-Testable Items):** Statements in epic scopes such as "API docs", "e2e for creating HCs", and "input to OSDOCS-23263" are delivery tasks rather than product behavior assertions; documentation accuracy is tracked operationally in `TC-OPS-001` and Section 8.3 rather than generating tautological scenarios.

### 2.4 Acceptance Criteria Mapping

Every testable requirement traced from `OCPSTRAT-3843`, `CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, `CNTRLPLANE-37`, `CNTRLPLANE-5277`, `CNTRLPLANE-5278`, and `openshift/enhancements#2115` maps to defined test cases below:

| Acceptance Criterion | Source | Test Cases |
|---|---|---|
| AC-01 — `ConfigurablePKI` feature gate is disabled on `Default` and enabled on `TechPreviewNoUpgrade` across HyperShift manifests (until GA promotion to `Default`) | `OCPSTRAT-3843`, `CNTRLPLANE-5268`, PR `#10594` | TC-FUNC-001, TC-UPGRD-002 |
| AC-02 — `HostedCluster` and `HostedControlPlane` expose `spec.configuration.pki` mirroring `config.openshift.io` PKI types with CEL validation rejecting invalid algorithms, key sizes, or missing fields | `CNTRLPLANE-5255`, `CNTRLPLANE-4692`, `CNTRLPLANE-5269`, PR `#10595` | TC-FUNC-002 |
| AC-03 — HyperShift control-plane images and node-side binaries build and run on Go 1.27 with end-to-end native `crypto/x509` and `crypto/tls` ML-DSA support | `CNTRLPLANE-5256`, `CNTRLPLANE-5277`, PR `#10622` | TC-TVAL-001 |
| AC-04 — Certificate helpers issue, encode, reload, and validate CA and leaf certificates with RSA, ECDSA, and ML-DSA (including mixed issuer/leaf chains), rejecting mismatched keys or non-conforming parameters while leaving valid default RSA secrets unchanged | `CNTRLPLANE-5256`, `CNTRLPLANE-5278`, PR `#10625` | TC-FUNC-003 |
| AC-05 — Service-account token signing keys and OIDC JWKS remain RSA (RS256) and reject non-RSA private keys regardless of cluster PKI configuration | `CNTRLPLANE-5256`, `CNTRLPLANE-5278`, PR `#10625` | TC-NEG-001 |
| AC-06 — HostedCluster PKI policy resolves precedence (global defaults, category overrides, named certificate overrides) and propagates HO → HCP → all CPO-managed CAs/leaves and CLI creation flags | `OCPSTRAT-3843`, `CNTRLPLANE-5255`, `CNTRLPLANE-5256` | TC-FUNC-004 |
| AC-07 — HCCO reconciles a guest `config.openshift.io` PKI resource and HCCO-managed guest certs/CA bundles so guest operators honor the HostedCluster PKI config without breaking standalone cert names | `CNTRLPLANE-5255`, `CNTRLPLANE-4537` | TC-FUNC-005, TC-INTOP-002 |
| AC-08 — Every control-plane TLS endpoint and client interoperates with ECDSA and ML-DSA chains, supports per-component classical overrides and rollback, and fails handshakes with no silent downgrade for non-conforming peers | `CNTRLPLANE-5256`, `OCPSTRAT-3881` | TC-TVAL-002, TC-NEG-002 |
| AC-09 — Day-2 PKI changes reissue non-conforming certificates immediately; CPO CA rotation uses forward-only cross-signing and append-only trust bundles, and bounded pruning invalidates certificates signed by pruned CAs | `OCPSTRAT-3843`, `CNTRLPLANE-37`, `enhancements#2115` | TC-FUNC-006 |
| AC-10 — Node PKI material (ignition CA, kubelet client/serving certs, HAProxy, konnectivity agent) is delivered to new and existing nodes without unintended reboots/replacements, with defined Replace vs InPlace sequencing | `CNTRLPLANE-5257`, `CNTRLPLANE-4697` | TC-DEPLOY-001, TC-INTOP-002 |
| AC-11 — Adding/configuring `spec.configuration.pki` does not alter `hc-configuration-hash` for existing clusters, causing zero unintended NodePool rollouts or certificate churn across HO/CPO upgrades | `CNTRLPLANE-5255`, `CNTRLPLANE-5257`, `CNTRLPLANE-5269`, PR `#10595`, PR `#10622` | TC-UPGRD-001 |
| AC-12 — Version skew is handled cleanly: `spec.configuration.pki` is honored only for `5.2+` control planes and conditioned or rejected for pre-5.2 HostedClusters | `CNTRLPLANE-5255` | TC-UPGRD-002 |
| AC-13 — Multi-platform HostedCluster matrix (AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS, Karpenter/AutoNode), management-cluster isolation, and FIPS mode behave as specified | `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, `enhancements#2115` | TC-DEPLOY-002, TC-DEPLOY-003 |
| AC-14 — CPPKIO break-glass signers and customer/SRE kubeconfigs remain functional through rotation windows and align with the finalized CPPKIO policy scope | `CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-37` | TC-INTOP-001 |
| AC-15 — Certificate generation cost, TLS handshake wire/latency overhead, and management-cluster HCP density impact are measured against baseline without violating operator timeout budgets | `CNTRLPLANE-5256`, `PERFSCALE-6067`, `enhancements#2115` | TC-NFR-001 |
| AC-16 — PKI convergence status (`Progressing` during mismatch, steady-state no flapping, `Degraded` on failure), diagnostic artifacts, and user documentation accurately reflect runtime behavior | `enhancements#2115`, `CNTRLPLANE-5255`, `CNTRLPLANE-37` | TC-OPS-001 |
| AC-17 — Out-of-scope certificate surfaces (user-provided certs, custom CA bundles, `TLSSecurityProfile`) are unaffected by `spec.configuration.pki` | `OCPSTRAT-3843`, `enhancements#2115` | TC-NEG-002 |

---

## 3. Test Items and References

### 3.1 HyperShift Implementation PRs Analyzed (Live Status as of 2026-12-15)

| PR | Jira | State | Scope & Verified Coverage Summary |
|---|---|---|---|
| [openshift/hypershift#10594](https://github.com/openshift/hypershift/pull/10594) | `CNTRLPLANE-5268` | **Merged** (`main`, 2026-12-15) | Adds `ConfigurablePKI` management-cluster feature gate (enabled on `TechPreviewNoUpgrade`, disabled on `Default`) across four featuregate manifests and `hypershift-operator/featuregate/feature_test.go`. |
| [openshift/hypershift#10595](https://github.com/openshift/hypershift/pull/10595) | `CNTRLPLANE-5269` (sub-task of `CNTRLPLANE-4692`) | **Open** (targets `main` and depends on the gate from merged PR `#10594`) | Embeds `configv1alpha1.PKISpec` on `ClusterConfiguration.PKI`, strips `PKI` in `support/backwardcompat/backwardcompat.go`, adds upstream copy tests (`api/openshift/upstream_copies_test.go`), `hack/ocp-api-gen` tests, and HC/HCP CRD envtest suites. **Gaps:** no unit test in `support/backwardcompat/backwardcompat_test.go` for `PKI` stripping; no `onUpdate` rejection cases in CRD test suites; no controller wiring. |
| [openshift/hypershift#10622](https://github.com/openshift/hypershift/pull/10622) | `CNTRLPLANE-5277` | **Open** (CI pending) | Bumps HyperShift modules, Containerfiles/Dockerfiles, CI build root (`openshift-5.2` Go 1.27), and lint tooling to Go 1.27. Local lint, vet, unit tests, e2e compile, and CLI cross-compile passed; Prow e2e (including HO upgrade) and container builds pending CI. |
| [openshift/hypershift#10625](https://github.com/openshift/hypershift/pull/10625) | `CNTRLPLANE-5278` | **Open (Draft)** (rebased onto `main`; Go 1.27 dependency `#10622` remains open) | Refactors `support/certs` to `crypto.Signer` for RSA, ECDSA (P-256/P-384/P-521), and Go 1.27 ML-DSA (44/65/87), mixed chains, `ValidateKeyPair` enforcement, idempotent RSA reconciliation, and RSA-only enforcement for SA signing keys (`hostedcluster_controller.go`). Adds `support/certs/algorithms_test.go` and expands `tls_test.go` and caller tests. Local race tests and lint passed on the earlier Go 1.27 stack. The rebased head still needs Go 1.27 and fresh CI evidence. |

### 3.2 Jira Hierarchy and Related Upstream References

- **Primary Feature:** `OCPSTRAT-3843` — Configurable PKI for OCP (Parent outcome: `HPSTRAT-811`; Docs epic: `OSDOCS-23263`).
- **HyperShift Epics under `OCPSTRAT-3843`:**
  - `CNTRLPLANE-5255` — Configurable PKI API and propagation for HostedClusters (Stories: `CNTRLPLANE-4692`, `CNTRLPLANE-5268`, sub-task `CNTRLPLANE-5269`).
  - `CNTRLPLANE-5256` — Algorithm-agile control-plane certificates and ML-DSA support (Tasks/Stories: `CNTRLPLANE-5277`, `CNTRLPLANE-5278`; linked performance epic `PERFSCALE-6067`).
  - `CNTRLPLANE-5257` — Node certificate and trust delivery for PKI changes (interfaces with MCO `CNTRLPLANE-4697`).
  - `CNTRLPLANE-37` — CA rotation and trust pruning for hosted control planes (related to `OCPSTRAT-693`, `OCPSTRAT-3907`).
- **Traceability-Only / Dependent Features (not acceptance criteria for this plan):**
  - `OCPSTRAT-3881` (ML-DSA PKI), `OCPSTRAT-3907` (ML-DSA GA / upgrade gate / pruning), `OCPSTRAT-4059` (manual/guided re-key), `OCPSTRAT-4060` (automated upgrade-time re-key; parent of `CNTRLPLANE-5258`).
- **Public Design & Upstream API References:**
  - Enhancement proposal (open): [openshift/enhancements#2115](https://github.com/openshift/enhancements/pull/2115) — Configurable PKI for OpenShift.
  - Upstream `config.openshift.io/v1alpha1` PKI API (merged): [openshift/api#2645](https://github.com/openshift/api/pull/2645), [openshift/api#3060](https://github.com/openshift/api/pull/3060), [openshift/api#3150](https://github.com/openshift/api/pull/3150).
  - Upstream `pki.openshift.io/v1` observability API (merged, context only): [openshift/api#3233](https://github.com/openshift/api/pull/3233).
  - Unapproved HyperShift observability discussion draft (**proposal only, not acceptance criteria**): [PKI observability for HyperShift hosted control planes (csrwng gist, Draft 2026-12-14)](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e).
  - Component Readiness mapping repository: [openshift-eng/ci-test-mapping](https://github.com/openshift-eng/ci-test-mapping).

### 3.3 Software Components Under Test (`openshift/hypershift`)

- API & CRD manifests: `api/hypershift/v1beta1/hostedcluster_types.go`, `api/openshift/config/v1alpha1/pki_types.go`, `api/hypershift/v1beta1/featuregates/`.
- HyperShift Operator (HO): `hypershift-operator/featuregate/feature.go`, `hypershift-operator/controllers/hostedcluster/hostedcluster_controller.go`, `support/backwardcompat/backwardcompat.go`.
- Certificate helpers: `support/certs/tls.go`, `support/certs/keys.go` (PR `#10625`).
- Control Plane Operator (CPO) & HCCO: `control-plane-operator/controllers/hostedcontrolplane/pki/`, `control-plane-operator/hostedclusterconfigoperator/controllers/resources/`.
- Control Plane PKI Operator (CPPKIO): `control-plane-pki-operator/`.
- Ignition Server & Node-side agents: `ignition-server/controllers/local_ignitionprovider.go`, HAProxy, konnectivity agent, and `cmd/cluster` CLI flags.
- **Upstream coverage note (Core Component):** Upstream Go 1.27 stdlib (`crypto/mldsa`, `crypto/x509`, `crypto/tls`) and Kubernetes 1.38 (`OCPSTRAT-3677`) cover low-level cryptographic primitives; `openshift/library-go` (`PR #2590` / `CNTRLPLANE-4684`) covers standalone certlifecycle/cross-signing controllers. Downstream HyperShift tests must verify HyperShift-specific API mirroring, `support/certs`, CPO/HCCO/CPPKIO reconciliation, node userdata/ignition delivery, and HO upgrade safety.

---

## 4. Test Environment

| Aspect | Specification |
|---|---|
| Cluster Type / Topology | Disposable OpenShift management cluster running HyperShift Operator hosting one or more `HostedCluster` / `HostedControlPlane` control planes (`HighlyAvailable` and `SingleReplica` topologies) with worker `NodePool`s (`Replace` and `InPlace` upgrade strategies); local Go unit and CRD envtest environment for Tier 1–2 tests. |
| Platform / Cloud Provider | Primary pre-merge CI on AWS; post-merge periodic matrix across AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS, and Karpenter/AutoNode (per `CNTRLPLANE-5256` and `CNTRLPLANE-5257`), plus FIPS-enabled variant. |
| Version / Build / Release Image | `openshift/hypershift` `main` targeting `openshift-5.2` with Go 1.27 toolchain (PR `#10622`); `5.2+` HostedCluster release payloads for feature testing and `5.1` (pre-5.2) HostedCluster release payload for version-skew testing (`TC-UPGRD-002`). |
| Prerequisites / Tooling | Go 1.27 (`-mod=vendor`), `setup-envtest` (`make test-envtest-api-all`), `golangci-lint` v2.16.0 (`make lint`), `oc` / `kubectl`, `hypershift` CLI, `openssl` / Go x509 inspection tooling, management cluster with `TechPreviewNoUpgrade` feature set (until `ConfigurablePKI` promotes to `Default`), and `e2ev2` test binaries (`make e2ev2`). |

---

## 5. Test Cases

### 5.1 Testing Strategy and CI Placement Matrix

HyperShift is a **core control-plane component** (`openshift/hypershift`). New e2e tests introduced for this feature must be registered in [`openshift-eng/ci-test-mapping`](https://github.com/openshift-eng/ci-test-mapping) for Component Readiness monitoring.

| CI Tier | Scenario IDs | Count | Cost & Placement Justification |
|---|---|---|---|
| `unit` (incl. CRD envtest) | `TC-FUNC-001`, `TC-FUNC-002`, `TC-FUNC-003`, `TC-NEG-001` | 4 | Millisecond-to-second feedback on featuregate manifests, CEL schema rules, `support/certs` algorithm helpers, and SA signing-key invariants; cheapest gate on every PR. |
| `integration` | *(none new; existing CPPKIO baseline referenced in `TC-INTOP-001`)* | 0 | HyperShift `TESTING.md` favors colocated unit tests, CRD envtest, and `test/e2e/v2` over adding to legacy `test/integration/`. |
| `e2e-parallel` | `TC-FUNC-004`, `TC-FUNC-005`, `TC-TVAL-001`, `TC-TVAL-002`, `TC-DEPLOY-001`, `TC-INTOP-001`, `TC-INTOP-002`, `TC-OPS-001`, `TC-NEG-002` | 9 | Non-disruptive per-HostedCluster lifecycle, endpoint handshake, guest operator, node delivery, and negative boundary checks that can run concurrently across isolated HostedClusters. |
| `e2e-serial` | `TC-FUNC-006`, `TC-UPGRD-001`, `TC-UPGRD-002` | 3 | Mutates management-cluster HO version, exercises cross-signed CA rotation and trust pruning, or tests feature-gate / version-skew transitions requiring serialized control. |
| `e2e-periodic` | `TC-DEPLOY-002`, `TC-DEPLOY-003`, `TC-NFR-001` | 3 | Multi-platform matrix (6+ platforms), FIPS-enabled cluster runs, and multi-HCP management-cluster density/latency benchmarks are too costly for PR presubmits. |

**CI Placement Matrix (Downstream Repository):**

```text
openshift/hypershift:
  Pre-merge (unit / envtest):
    TC-FUNC-001, TC-FUNC-002, TC-FUNC-003, TC-NEG-001
    (+ unit subsets of TC-UPGRD-001, TC-UPGRD-002, TC-FUNC-004)
  Pre-merge (e2e-aws / e2e-aws-upgrade-hypershift-operator):
    TC-FUNC-004, TC-FUNC-005, TC-FUNC-006, TC-TVAL-001, TC-TVAL-002,
    TC-DEPLOY-001, TC-INTOP-001, TC-INTOP-002, TC-UPGRD-001, TC-UPGRD-002,
    TC-OPS-001, TC-NEG-002
  Post-merge periodic (platform matrix, FIPS, perf/density):
    TC-DEPLOY-002, TC-DEPLOY-003, TC-NFR-001
```

**Coverage Reconciliation Summary (19 scenarios total):**
- **Covered (Merged on `main`):** 1 (`TC-FUNC-001` via PR `#10594`).
- **Partial (Open / Draft PRs, unmerged or with identified gaps):** 5 (`TC-FUNC-002` via PR `#10595`, `TC-FUNC-003` via draft PR `#10625`, `TC-TVAL-001` via PR `#10622`, `TC-UPGRD-001` via PRs `#10595`/`#10622`, `TC-NEG-001` via draft PR `#10625`).
- **Not Covered (Unimplemented):** 13 (`TC-FUNC-004`, `TC-FUNC-005`, `TC-FUNC-006`, `TC-TVAL-002`, `TC-DEPLOY-001`, `TC-DEPLOY-002`, `TC-DEPLOY-003`, `TC-INTOP-001`, `TC-INTOP-002`, `TC-UPGRD-002`, `TC-NFR-001`, `TC-OPS-001`, `TC-NEG-002`).

---

### 5.2 Functional Validation Scenarios

#### TC-FUNC-001: Management-Cluster `ConfigurablePKI` Feature Gate Manifests and Wiring

**CI Tier:** `unit`

**Coverage Status:** `[COVERED]` — Merged in [openshift/hypershift#10594](https://github.com/openshift/hypershift/pull/10594) (`CNTRLPLANE-5268`).

**Target File:** `openshift/hypershift/hypershift-operator/featuregate/feature_test.go` and `api/hypershift/v1beta1/featuregates/featureGate-{Hypershift,SelfManagedHA}-{Default,TechPreviewNoUpgrade}.yaml`

**Objective:** Verify `ConfigurablePKI` is registered in HyperShift Operator feature-gate handling, disabled in `Default` feature sets, and enabled in `TechPreviewNoUpgrade` feature sets (and verify update once promoted to `Default` for 5.2 GA).

**Preconditions:** Checkout of `openshift/hypershift` `main` containing commit from PR `#10594` and Go toolchain installed.

**Run:** `go test -mod=vendor -count=1 ./hypershift-operator/featuregate/...`

| Step | Action | Expected Result |
|---|---|---|
| 1 | Inspect all four featuregate YAML manifests under `api/hypershift/v1beta1/featuregates/` and `cmd/install/assets/crds/hypershift-operator/payload-manifests/featuregates/` | `ConfigurablePKI` appears under `disabled` for `Default` manifests and under `enabled` for `TechPreviewNoUpgrade` manifests. |
| 2 | Execute `go test -mod=vendor -count=1 ./hypershift-operator/featuregate/...` (`feature_test.go`) | All featuregate unit tests pass with `ConfigurablePKI` recognized for the expected feature sets. |

#### TC-FUNC-002: `HostedCluster` and `HostedControlPlane` PKI API Schema, Parity, and CEL Validation

**CI Tier:** `unit` (Go unit + CRD envtest)

**Coverage Status:** `[PARTIAL]` — Implemented in open PR [openshift/hypershift#10595](https://github.com/openshift/hypershift/pull/10595) (`CNTRLPLANE-5269`); gaps: missing `onUpdate` rejection cases in CRD test suites, ML-DSA schema validation not yet present in `config/v1alpha1` copy, and PR is unmerged.

**Target File:** `openshift/hypershift/cmd/install/assets/crds/hypershift-operator/tests/hostedclusters.hypershift.openshift.io/featuregated.hostedclusters.pki.testsuite.yaml`, `cmd/install/assets/crds/hypershift-operator/tests/hostedcontrolplanes.hypershift.openshift.io/featuregated.hostedcontrolplanes.pki.testsuite.yaml`, `api/openshift/upstream_copies_test.go`

**Objective:** Verify `spec.configuration.pki` on `HostedCluster` and `HostedControlPlane` matches upstream `config.openshift.io` PKI serialization, accepts valid RSA/ECDSA (and future ML-DSA) policies, rejects malformed parameters on create and update, and is absent from `Default` CRDs while gated.

**Preconditions:** Branch with PR `#10595` applied, `setup-envtest` available, and `make verify-crd-schema` tooling installed.

**Run:** `go test -mod=vendor ./api/openshift/... ./hack/ocp-api-gen/... && make test-envtest-ocp`

| Step | Action | Expected Result |
|---|---|---|
| 1 | Run `TestUpstreamCopiesSerializeLikeUpstream` and `TestShapeDifferences` in `api/openshift/upstream_copies_test.go` | HyperShift's copied `PKISpec` matches upstream `openshift/api` JSON/YAML shape without unintentional drift. |
| 2 | Run CRD envtest suites for `hostedclusters` and `hostedcontrolplanes` (`featuregated.*.pki.testsuite.yaml`) covering omitted `pki`, valid RSA/ECDSA defaults, invalid RSA key sizes, missing sub-structs, and valid/invalid updates | Valid configs pass admission; invalid create and update payloads fail with CEL validation errors; `Default` CRD omits `spec.configuration.pki` until GA gate promotion. |
| 3 | Run `make verify-crd-schema` against `main` | No breaking CRD schema regressions are introduced on existing fields. |

#### TC-FUNC-003: Algorithm-Agile Certificate Helpers (RSA, ECDSA, ML-DSA, Mixed Chains, Idempotency)

**CI Tier:** `unit`

**Coverage Status:** `[PARTIAL]` — Implemented in draft PR [openshift/hypershift#10625](https://github.com/openshift/hypershift/pull/10625) (`CNTRLPLANE-5278`). The draft targets `main` and requires Go 1.27 from open PR `#10622`.

**Target File:** `openshift/hypershift/support/certs/algorithms_test.go`, `support/certs/tls_test.go`, `control-plane-operator/controllers/hostedcontrolplane/pki/{cert,etcd,kas}_test.go`

**Objective:** Verify `support/certs` generates, PEM-encodes/decodes, validates, and reconciles CA and leaf certificates for RSA (2048/3072/4096), ECDSA (P-256/P-384/P-521), and Go 1.27 ML-DSA (44/65/87), including mixed issuer/leaf algorithm chains and idempotent preservation of existing valid RSA Secrets.

**Preconditions:** Branch with PR `#10622` (Go 1.27) and draft PR `#10625` applied.

**Run:** `go test -mod=vendor -race -count=1 ./support/certs/... ./control-plane-operator/controllers/hostedcontrolplane/pki/...`

| Step | Action | Expected Result |
|---|---|---|
| 1 | Execute `TestGeneratePrivateKey`, `TestPemToPrivateKey`, `TestPrivateKeyToPem`, and `TestGenerateSelfSignedCertificate` in `support/certs/algorithms_test.go` | RSA keeps PKCS#1 PEM headers and RSA-2048 zero-config default; ECDSA and Go 1.27 seed-only ML-DSA encode via PKCS#8 and round-trip cleanly; legacy PKCS#1/SEC1 PEM blocks decode without error. |
| 2 | Execute `TestValidateKeyPair`, `TestGenerateSignedCertificate`, `TestReconcileSelfSignedCA`, and `TestReconcileSignedCert` in `support/certs/tls_test.go` | Mixed CA/leaf chains (e.g., ECDSA or ML-DSA leaf signed by RSA CA and vice versa) validate with proper SKID/AKID chaining; mismatched keys or wrong explicit `KeyConfig` fail validation; invalid `KeyConfig` errors without mutating existing Secrets. |
| 3 | Reconcile existing valid RSA CA and leaf Secrets under default (zero) `KeyConfig` | Existing Secrets remain byte-identical without spurious rotation. |

#### TC-FUNC-004: HostedCluster PKI Policy Precedence, HO → HCP Propagation, CPO Reconciliation, and CLI Flags

**CI Tier:** `e2e-parallel` (complemented by unit tests in `hypershift-operator/controllers/hostedcluster/` and `control-plane-operator/controllers/hostedcontrolplane/pki/`)

**Coverage Status:** `[NOT COVERED]` — Controller wiring and CLI flags not yet implemented (`CNTRLPLANE-4692`, `CNTRLPLANE-5255`, `CNTRLPLANE-5256`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go` (not yet created; unit coverage in `control-plane-operator/controllers/hostedcontrolplane/pki/`)

**Objective:** Verify a `HostedCluster` created with global defaults, category overrides (signer/serving/client), and named certificate overrides propagates `spec.configuration.pki` from HO to `HostedControlPlane` and causes CPO to generate conforming CAs and leaf certificates across all managed control-plane components.

**Preconditions:** Management cluster with `ConfigurablePKI` enabled, `5.2+` release payload, and controller wiring merged (`CNTRLPLANE-4692` / `CNTRLPLANE-5256`).

| Step | Action | Expected Result |
|---|---|---|
| 1 | Create HostedClusters using `spec.configuration.pki` (and `hypershift create cluster` CLI flags once implemented) specifying distinct global, category (CA/server/client), and named certificate overrides across RSA-4096, ECDSA, and ML-DSA profiles | HO mirrors `spec.configuration.pki` identically onto `HostedControlPlane.spec.configuration.pki`; clusters reach `Available=True`. |
| 2 | Inspect all CPO-managed CA and leaf Secrets (KAS, etcd, konnectivity, OAuth, ignition server, aggregator, kubelet client, CSI/webhooks, metrics) | Every certificate matches the most-specific-wins resolved key algorithm and parameters, while service-account signing remains RSA (RS256). |

#### TC-FUNC-005: HCCO Guest Data-Plane PKI Resource Reconciliation and In-Cluster Operator Compliance

**CI Tier:** `e2e-parallel` (complemented by unit tests in `control-plane-operator/hostedclusterconfigoperator/controllers/resources/resources_test.go`)

**Coverage Status:** `[NOT COVERED]` — HCCO guest PKI reconciliation not yet implemented (`CNTRLPLANE-5255`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go` and `control-plane-operator/hostedclusterconfigoperator/controllers/resources/resources_test.go`

**Objective:** Verify HCCO reconciles a guest `config.openshift.io` `PKI` resource from `HostedControlPlane.spec.configuration.pki` and propagates HCCO-managed guest certificates and CA bundles so guest data-plane operators (service-ca, OLM, network) honor the HostedCluster PKI policy with standalone certificate names preserved.

**Preconditions:** Running `5.2+` HostedCluster with `spec.configuration.pki` configured and guest operators supporting `ConfigurablePKI` (`CNTRLPLANE-4537`).

| Step | Action | Expected Result |
|---|---|---|
| 1 | Read the guest cluster's singleton `config.openshift.io` `PKI` resource (`cluster`) | Resource exists and its spec matches `HostedControlPlane.spec.configuration.pki`. |
| 2 | Inspect certificates issued by guest operators (service-ca, OLM, network) and HCCO-pushed CA bundles/certs | Guest certificates conform to the configured algorithms/parameters and retain standard standalone certificate names. |
| 3 | Manually patch the guest cluster's `config.openshift.io` `PKI` resource (`cluster`) to a different algorithm/policy | HCCO detects the drift and reconciles the guest `PKI` spec back to `HostedControlPlane.spec.configuration.pki`. |

#### TC-FUNC-006: Day-2 PKI Reconfiguration, Cross-Signed CA Rotation, and Bounded Trust Pruning

**CI Tier:** `e2e-serial`

**Coverage Status:** `[NOT COVERED]` — CA rotation and pruning engine not yet implemented (`CNTRLPLANE-37`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_rotation_test.go` (not yet created)

**Objective:** Verify modifying `spec.configuration.pki` on a running HostedCluster immediately reissues non-conforming leaves, rotates CPO root/signer CAs with forward-only cross-signing and append-only trust bundles without breaking active clients/kubeconfigs, and prunes superseded CA roots within the documented window.

**Preconditions:** Healthy running `5.2+` HostedCluster provisioned with classical RSA-2048 PKI, active workload, and saved pre-rotation admin/customer kubeconfig.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Patch `HostedCluster.spec.configuration.pki` to switch to ECDSA (and in a second pass, ML-DSA) and monitor KAS availability and workload traffic | Non-conforming certificates reissue immediately without waiting for natural expiry; new signer CAs are cross-signed by old CAs and trust bundles are append-only; existing kubeconfig and nodes remain connected. |
| 2 | Trigger/complete the bounded old-CA pruning action per `CNTRLPLANE-37` | Superseded root CA and cross-signed intermediate are removed from KAS, kubelet, and guest trust bundles within the bounded window. |
| 3 | Attempt API authentication using a certificate signed exclusively by the pruned old CA | TLS verification fails and access is rejected; newly issued certificates continue operating cleanly. |

---

### 5.3 Testing & Validation / Toolchain & Endpoint Compatibility Scenarios

#### TC-TVAL-001: Go 1.27 Toolchain Build and Native ML-DSA Runtime Verification

**CI Tier:** `e2e-parallel` (plus build/unit verification on every PR)

**Coverage Status:** `[PARTIAL]` — Build and local unit/compile checks implemented in open PR [openshift/hypershift#10622](https://github.com/openshift/hypershift/pull/10622) (`CNTRLPLANE-5277`); Prow e2e and container image builds pending CI.

**Target File:** `openshift/hypershift/go.mod`, `.ci-operator.yaml`, `support/certs/algorithms_test.go` (PR `#10625`), and `test/e2e/` presubmit suites

**Objective:** Verify all Go-built HyperShift control-plane images, operator binaries, CLI release binaries, and Go node-side agents (konnectivity agent) compile cleanly with Go 1.27 and execute native `crypto/x509` and `crypto/tls` ML-DSA certificate verification without toolchain regressions, and separately verify C-based HAProxy (`haproxy-router-haproxy32` release image) TCP-passthrough / OpenSSL TLS compatibility.

**Preconditions:** Branch with PR `#10622` applied, Go 1.27 CI build root available, and `5.2+` release payload containing the `haproxy-router-haproxy32` image.

**Run:** `make lint && make vet && make test-linter && go test -mod=vendor ./support/certs/... ./support/util/...`

| Step | Action | Expected Result |
|---|---|---|
| 1 | Build Go control-plane, operator, CLI, and Go node-side agent (konnectivity) binaries and container images using Go 1.27 (`Containerfile.{operator,control-plane,cli}`, `.ci-operator.yaml`) | All Go targets build with Go 1.27 and pass `make lint`, `make vet`, `make staticcheck`, and `make verify-quick`. |
| 2 | Run Go 1.27 `crypto/x509` and `crypto/tls` ML-DSA certificate chain verification and TLS handshake tests in built Go control-plane and konnectivity agent environments | ML-DSA certificate chains verify end-to-end over TLS 1.3 with zero runtime panics or compatibility regressions. |
| 3 | Verify the C-based HAProxy image from the release payload (`haproxy-router-haproxy32`) passes node-side `apiserver-haproxy` TCP-passthrough traffic and any HAProxy TLS-terminating paths (shared ingress / router) with ECDSA and ML-DSA handshakes | Node-side `apiserver-haproxy` forwards TLS traffic transparently in `mode tcp` without truncation on larger ML-DSA handshakes, and TLS-terminating HAProxy paths match the OpenSSL/release TLS support matrix (with any compatibility gaps surfaced explicitly). |

#### TC-TVAL-002: Control-Plane TLS Endpoint Matrix, Per-Component Classical Override, and Rollback

**CI Tier:** `e2e-parallel`

**Coverage Status:** `[NOT COVERED]` — Endpoint ML-DSA wiring and override validation not yet implemented (`CNTRLPLANE-5256`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_endpoints_test.go` (not yet created; pattern aligned with `test/e2e/v2/tests/control_plane_tls_operator_test.go`)

**Objective:** Verify every control-plane TLS endpoint and client (KAS, etcd, konnectivity, OAuth, ignition server, HCP router/Routes, cloud passthrough LBs, CPO/HCCO/CPPKIO clients) completes TLS handshakes with ECDSA and ML-DSA chains, respects a per-component classical override (such as keeping the KAS serving certificate classical), and supports rollback to a classical policy.

**Preconditions:** HostedCluster provisioned on `5.2+` with ML-DSA PKI enabled and Go 1.27 control-plane images.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Verify TLS handshakes and presented leaf/CA algorithms across KAS, etcd, konnectivity, OAuth, ignition server, HCP router/Routes, and cloud passthrough LBs | All endpoints present conforming chains and complete TLS handshakes with CPO, HCCO, and CPPKIO clients; HostedCluster stays healthy. |
| 2 | Configure a per-component classical override on the KAS serving certificate while leaving remaining control-plane certs on ML-DSA, then roll back cluster-wide policy to classical ECDSA/RSA | KAS serving cert transitions to the classical override independently; cluster-wide rollback restores healthy classical handshakes across all endpoints. |

---

### 5.4 Deployment / Topology & Node Delivery Scenarios

#### TC-DEPLOY-001: Node PKI Delivery, Live Trust Updates, and Replace vs InPlace NodePool Behavior

**CI Tier:** `e2e-parallel`

**Coverage Status:** `[NOT COVERED]` — Node certificate/trust delivery mechanisms not yet implemented (`CNTRLPLANE-5257`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_nodes_test.go` (not yet created; complements `ignition-server/controllers/local_ignitionprovider_test.go`)

**Objective:** Verify worker nodes receive updated CA bundles and conforming kubelet client/serving certificates (via CSR), ignition userdata CA, node-side HAProxy, and konnectivity agent certs across both new-node bootstrap and existing-node PKI updates without unnecessary reboots/replacements, for both `Replace` and `InPlace` NodePools.

**Preconditions:** `5.2+` HostedCluster with at least one `Replace` NodePool and one `InPlace` NodePool.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Provision a new NodePool on a HostedCluster with ECDSA/ML-DSA PKI and inspect kubelet client/serving certs, node-side HAProxy, konnectivity agent, and RHCOS Ignition fetch | New nodes bootstrap cleanly against the ignition server (including ML-DSA ignition server cert), join as `Ready`, and hold conforming kubelet certs. |
| 2 | Apply a Day-2 PKI policy change / CA rotation on existing `Replace` and `InPlace` NodePools and scale up an additional node during and after the cross-signed window | Existing nodes receive updated trust bundles and rotated kubelet CSR certs with zero unnecessary reboots (or at most one sequenced rollout where unavoidable per `CNTRLPLANE-5257`); newly scaled nodes bootstrap cleanly before and after pruning. |

#### TC-DEPLOY-002: Multi-Platform Matrix and Management-Cluster PKI Isolation

**CI Tier:** `e2e-periodic`

**Coverage Status:** `[NOT COVERED]` — Platform matrix periodic jobs not yet implemented (`CNTRLPLANE-5256`, `CNTRLPLANE-5257`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go` executed via platform periodic Prow jobs (AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS, Karpenter/AutoNode)

**Objective:** Verify HostedCluster PKI creation and Day-2 rotation across all supported HyperShift platforms (accounting for platform-specific userdata/ignition delivery and cloud passthrough LBs) and confirm complete isolation between the management cluster's PKI policy and each HostedCluster's PKI policy.

**Preconditions:** Periodic CI infrastructure available for AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS, and Karpenter/AutoNode with `5.2+` payloads.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Provision HostedClusters with distinct PKI policies (e.g., one ECDSA, one ML-DSA, one omitted/Legacy) on the same management cluster | Each HostedCluster enforces only its own `spec.configuration.pki`; management-cluster PKI configuration has zero effect on hosted control planes or guest data planes. |
| 2 | Run the HostedCluster PKI creation and node-join suite on each supported platform in the periodic matrix | Clusters reach `Available=True` with conforming control-plane and node certificates across all platforms; any platform LB limitations (e.g., external passthrough/proxy compatibility) are explicitly surfaced. |
| 3 | On each supported platform cluster, apply a Day-2 `spec.configuration.pki` policy change and verify control-plane and node certificate rotation completes | Rotated control-plane and node certificates converge to the new policy without losing node connectivity or platform LB reachability; any platform-specific rotation or LB limitations are explicitly surfaced. |

#### TC-DEPLOY-003: FIPS-Mode PKI Behavior Across RSA, ECDSA, and ML-DSA

**CI Tier:** `e2e-periodic`

**Coverage Status:** `[NOT COVERED]` — FIPS validation not yet implemented (`CNTRLPLANE-5256`, `CNTRLPLANE-5277`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go` (FIPS periodic lane)

**Objective:** Verify key generation, PEM encoding, certificate verification, and TLS handshakes for RSA, ECDSA, and ML-DSA operate cleanly under FIPS mode on FIPS-enabled management and hosted clusters, or fail clearly with actionable errors for any FIPS-disallowed parameter set.

**Preconditions:** FIPS-enabled management cluster and FIPS-enabled `5.2+` HostedCluster nodes with Go 1.27 images.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Provision FIPS-enabled HostedClusters configured with FIPS-compliant RSA, ECDSA, and ML-DSA profiles | Control-plane pods and worker nodes start without FIPS crypto panics; TLS handshakes succeed across control-plane and data-plane paths. |
| 2 | Verify behavior if a non-FIPS-compliant parameter is configured on a FIPS cluster | Behavior matches the documented FIPS policy with explicit status/error reporting and no silent downgrade. |

---

### 5.5 Interoperability Scenarios

#### TC-INTOP-001: CPPKIO Break-Glass Signers and Admin Kubeconfig Continuity

**CI Tier:** `e2e-parallel` (backed by existing CPPKIO unit tests under `control-plane-pki-operator/` and baseline `test/integration/control_plane_pki_operator_test.go`)

**Coverage Status:** `[NOT COVERED]` — CPPKIO PKI policy integration not yet implemented (`CNTRLPLANE-5256`; policy scope decision open in `CNTRLPLANE-5255`).

**Target File:** `openshift/hypershift/control-plane-pki-operator/certificatesigningcontroller/certificatesigningcontroller_test.go` and proposed `test/e2e/v2/tests/hosted_cluster_pki_test.go`

**Objective:** Verify Control Plane PKI Operator (CPPKIO) break-glass customer/SRE signers interoperate with the updated `library-go` certrotation PKI API, maintain kubeconfig validity through cross-signed CA transitions, and adhere to the finalized scope decision on whether break-glass certs follow `spec.configuration.pki`.

**Preconditions:** HostedCluster with CPPKIO active, finalized design decision in `CNTRLPLANE-5255`, and `CNTRLPLANE-5256` CPPKIO updates merged.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Issue customer/SRE break-glass credentials via CPPKIO on a HostedCluster with configured PKI | Issued certificates match the approved CPPKIO policy (following HC PKI config or independent profile as decided in `CNTRLPLANE-5255`) and authenticate to KAS. |
| 2 | Rotate CPO signer CAs (`TC-FUNC-006`) and test break-glass kubeconfig access during and after the cross-signed window | Break-glass credentials remain valid throughout the cross-signed transition window and fail cleanly after the documented pruning cutoff; revocation (`certificaterevocationcontroller`) continues working. |

#### TC-INTOP-002: Guest Operator, Webhook CA Bundle, and MCO Kubelet PKI Interoperability

**CI Tier:** `e2e-parallel`

**Coverage Status:** `[NOT COVERED]` — Cross-component guest operator and MCO kubelet PKI wiring not yet implemented (`CNTRLPLANE-5255`, `CNTRLPLANE-5257`, `CNTRLPLANE-4537`, `CNTRLPLANE-4697`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go`

**Objective:** Verify HostedCluster PKI changes interoperate seamlessly with MCO kubelet PKI configuration fields (`CNTRLPLANE-4697`) and guest-cluster platform operators (`service-ca-operator` append-only trust, OLM, aggregated API services, admission webhooks) with zero webhook or aggregated-API disruption during rotation.

**Preconditions:** `5.2+` HostedCluster with guest `service-ca-operator` append-only trust (`CNTRLPLANE-4537`), OLM, and MCO kubelet PKI fields (`CNTRLPLANE-4697`) present.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Trigger a PKI algorithm transition on a HostedCluster with active admission webhooks and service-ca-backed aggregated API services | Webhook CA bundles remain append-only during rotation so existing serving certs continue verifying until replaced; zero admission or aggregated-API outages occur. |
| 2 | Verify MCO-rendered kubelet configuration and MCS config map inputs on guest worker nodes | Kubelet PKI fields from `CNTRLPLANE-4697` align with `HostedCluster.spec.configuration.pki` without conflicting file writes or node degradation. |

---

### 5.6 Upgrade, Rollback, and Version-Skew Scenarios

#### TC-UPGRD-001: HyperShift Operator Upgrade Safety — Zero `hc-configuration-hash` Drift and Zero Unintended Rollouts

**CI Tier:** `e2e-serial` (plus unit test in `support/backwardcompat/backwardcompat_test.go`)

**Coverage Status:** `[PARTIAL]` — `PKI` stripping in `GetBackwardCompatibleConfigHash` implemented in open PR [openshift/hypershift#10595](https://github.com/openshift/hypershift/pull/10595) and Go 1.27 bump in open PR [openshift/hypershift#10622](https://github.com/openshift/hypershift/pull/10622); **gaps:** no dedicated unit test in `support/backwardcompat/backwardcompat_test.go` asserting `PKI` exclusion, and `e2e-aws-upgrade-hypershift-operator` CI results are still pending.

**Target File:** `openshift/hypershift/support/backwardcompat/backwardcompat_test.go` and `test/e2e/upgrade_hypershift_operator_test.go` (`TestUpgradeHyperShiftOperator`)

**Objective:** Verify deploying/upgrading the HyperShift Operator (with Go 1.27 and `ClusterConfiguration.PKI`) against pre-existing HostedClusters with absent `spec.configuration.pki` leaves `hc-configuration-hash` unchanged, triggers zero unintended NodePool rollouts, and causes zero certificate churn.

**Preconditions:** Pre-upgrade management cluster running existing HostedClusters with valid RSA-2048 certificates and omitted `spec.configuration.pki`.

**Run:** `go test -mod=vendor -count=1 ./support/backwardcompat/...` (and Prow job `e2e-aws-upgrade-hypershift-operator` running `TestUpgradeHyperShiftOperator`)

| Step | Action | Expected Result |
|---|---|---|
| 1 | Run unit tests in `support/backwardcompat/backwardcompat_test.go` comparing `GetBackwardCompatibleConfigHash` with `PKI == nil` vs populated `PKI` (gap: add dedicated case) | Hash output is identical whether `PKI` is nil or populated, preventing ignition-payload hash skew between new HO and older CPO. |
| 2 | Execute `TestUpgradeHyperShiftOperator` (`e2e-aws-upgrade-hypershift-operator`) upgrading HO from baseline to the new image | Existing HostedClusters remain `Available=True` with zero NodePool rollouts, unchanged `hc-configuration-hash`, and zero unsolicited certificate Secret mutations (Legacy defaults preserved). |

#### TC-UPGRD-002: HO → HCP Version-Skew Enforcement (`5.2+` Only) and Feature-Gate Lifecycle

**CI Tier:** `e2e-serial` (complemented by unit tests in `hypershift-operator/controllers/hostedcluster/hostedcluster_controller_test.go`)

**Coverage Status:** `[NOT COVERED]` — Version-skew gating for pre-5.2 control planes and gate-off regression tests not yet implemented (`CNTRLPLANE-5255`).

**Target File:** `openshift/hypershift/hypershift-operator/controllers/hostedcluster/hostedcluster_controller_test.go` and proposed `test/e2e/v2/tests/hosted_cluster_pki_upgrade_test.go`

**Objective:** Verify `spec.configuration.pki` is honored only for `5.2+` control planes (conditioned or rejected on pre-5.2 HostedClusters), verify gate-off (`Default` feature set during Tech Preview) regression safety, and verify safe HostedCluster control-plane upgrade from `5.1` to `5.2` followed by Day-2 PKI enablement.

**Preconditions:** Management cluster running `5.2` HO with both `5.1` (pre-5.2) and `5.2` HostedCluster release payloads available.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Attempt to configure `spec.configuration.pki` on a `5.1` (pre-5.2) HostedCluster managed by `5.2` HO | HO rejects or surfaces an explicit unsupported/version-skew condition per `CNTRLPLANE-5255` without corrupting the `5.1` control plane or triggering a rollout. |
| 2 | Upgrade the `5.1` HostedCluster (with omitted `pki`) to `5.2`, verify zero unsolicited cert rotation, then configure `spec.configuration.pki` post-upgrade | Upgrade completes with Legacy defaults preserved; post-upgrade PKI edit reconciles conforming certificates cleanly. |
| 3 | Verify HostedCluster provisioning on a management cluster with `ConfigurablePKI` disabled (`Default` feature set while in Tech Preview) | Existing HostedCluster creation and sibling `spec.configuration` fields continue working with zero regression. |

---

### 5.7 Non-Functional Scenarios

#### TC-NFR-001: Management-Cluster HCP Density, TLS Handshake Latency, and Certificate Generation Cost

**CI Tier:** `e2e-periodic` (coordinated with `PERFSCALE-6067`)

**Coverage Status:** `[NOT COVERED]` — Performance and density benchmarks not yet implemented; numeric pass/fail thresholds pending `PERFSCALE-6067` (`CNTRLPLANE-5256`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/` performance/benchmark harness coordinated with `PERFSCALE-6067` (not yet created)

**Objective:** Measure and compare certificate generation time, TLS/mTLS handshake wire size and latency (against the ~14 KB TCP IW10 window), webhook admission latency, and management-cluster CPU/memory overhead across multiple concurrent HostedClusters using RSA-2048 (baseline), RSA-4096, ECDSA, and ML-DSA profiles.

**Preconditions:** Dedicated scale/performance management cluster hosting multiple HostedClusters with metrics collection enabled and `PERFSCALE-6067` baseline tooling configured.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Benchmark certificate generation duration and TLS handshake latency (kubelet→KAS, konnectivity, etcd mTLS, admission webhooks, aggregated APIs) across RSA-2048, RSA-4096, ECDSA, and ML-DSA HostedClusters | Measurements are recorded against RSA-2048 baseline; ECDSA demonstrates lower handshake latency than RSA-4096; admission webhooks stay within timeout budgets (2–3s tight operator budgets / 10s default). |
| 2 | Run multi-HCP density workload on a management cluster under ML-DSA and ECDSA profiles | Management-cluster CPU/memory utilization and HostedCluster bring-up times are recorded and evaluated against thresholds agreed in `PERFSCALE-6067` before GA sign-off. |

---

### 5.8 Operational / Day-2 Scenarios

#### TC-OPS-001: PKI Convergence Status Reporting, Diagnostics, and Documentation Accuracy

**CI Tier:** `e2e-parallel` (plus documentation review)

**Coverage Status:** `[NOT COVERED]` — HyperShift status/observability surface not yet finalized or implemented (`enhancements#2115`, `CNTRLPLANE-5255`, `OSDOCS-23263`; [csrwng gist](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e) is an unapproved proposal only).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_test.go` and `docs/content/` (`mkdocs.yml` nav)

**Objective:** Verify PKI convergence status reporting (`Progressing` while managed certificates do not match desired policy, clearing upon convergence, no flapping during routine expiry rotation or unrelated upgrades, and `Degraded` on invalid/unrecoverable PKI errors), diagnostic collection (`must-gather` / guest dump), and HyperShift documentation accuracy.

**Preconditions:** HostedCluster with PKI status reporting implemented per finalized design and updated HyperShift docs (`docs/content` + `OSDOCS-23263`).

| Step | Action | Expected Result |
|---|---|---|
| 1 | Trigger a Day-2 PKI policy change and observe HostedCluster/HostedControlPlane status conditions and guest ClusterOperator conditions through convergence, then observe an idle cluster across normal rotation | Status reports `Progressing=True` while non-conforming certificates exist, clears to `Progressing=False` within bounded convergence time, and does not flap during routine expiry rotation or upgrades. |
| 2 | Once the status design is finalized, induce a PKI reconciliation failure (e.g., invalid/unrecoverable signing state), observe status conditions, and remediate the fault to restore reconciliation | Relevant HostedCluster, HostedControlPlane, and guest ClusterOperator conditions transition to `Degraded=True` with an actionable message during the failure and recover cleanly to `Degraded=False` after remediation. |
| 3 | Collect `hypershift dump cluster` / `must-gather` artifacts and verify documented configuration/troubleshooting procedures in `docs/content` | Diagnostic bundles capture PKI spec, status conditions, and relevant events without leaking private key material; documented commands and limitations match observed behavior. *(Note: if the `ControlPlanePKI` / filtered `pki.openshift.io/v1` proposal is approved later, add dedicated API/metrics verification cases.)* |

---

### 5.9 Negative & Boundary Scenarios

#### TC-NEG-001: Service-Account Token Signing Key and OIDC JWKS RSA-Only (RS256) Invariant

**CI Tier:** `unit`

**Coverage Status:** `[PARTIAL]` — Covered in draft PR [openshift/hypershift#10625](https://github.com/openshift/hypershift/pull/10625) (`CNTRLPLANE-5278`). The draft targets `main` and requires Go 1.27 from open PR `#10622`.

**Target File:** `openshift/hypershift/hypershift-operator/controllers/hostedcluster/hostedcluster_controller_test.go` (`TestServiceAccountSigningKeyBytes`) and `control-plane-operator/controllers/hostedcontrolplane/pki/sa.go`

**Objective:** Verify service-account token signing keys and OIDC JWKS remain strictly RSA (RS256) for cloud STS / workload identity compatibility and reject non-RSA private keys (such as ECDSA or ML-DSA).

**Preconditions:** Go 1.27 from PR `#10622` and the certificate changes from draft PR `#10625` available in the same build.

**Run:** `go test -mod=vendor -count=1 -run TestServiceAccountSigningKeyBytes ./hypershift-operator/controllers/hostedcluster/...`

| Step | Action | Expected Result |
|---|---|---|
| 1 | Execute `TestServiceAccountSigningKeyBytes` with a Secret containing a PKCS#8 ECDSA (or ML-DSA) private key | `HostedClusterReconciler.serviceAccountSigningKeyBytes` rejects the non-RSA key with an explicit `"must be an RSA"` error. |
| 2 | Inspect `certs.PrivateKey()` usage in `control-plane-operator/controllers/hostedcontrolplane/pki/sa.go` and generated OIDC JWKS | Service-account signing continues generating RSA keys (`RS256`) regardless of cluster PKI policy. |

#### TC-NEG-002: Out-of-Scope Certificate Non-Interference and No Silent Algorithm Downgrade

**CI Tier:** `e2e-parallel` (plus unit tests for certificate reconciliation exclusions)

**Coverage Status:** `[NOT COVERED]` — End-to-end policy enforcement and non-interference tests not yet implemented (`OCPSTRAT-3843`, `CNTRLPLANE-5256`, `OCPSTRAT-3881`).

**Target File:** Proposed: `openshift/hypershift/test/e2e/v2/tests/hosted_cluster_pki_negative_test.go` (not yet created)

**Objective:** Verify `spec.configuration.pki` does not alter out-of-scope certificate surfaces (user-provided serving certs, custom CA bundles, `TLSSecurityProfile` cipher/protocol settings) and verify that a client incapable of verifying the configured algorithm (e.g., classical-only client connecting to an ML-DSA endpoint) fails the TLS handshake with no silent downgrade.

**Preconditions:** `5.2+` HostedCluster configured with custom user-provided serving certificate / `additionalTrustBundle`, explicit `TLSSecurityProfile`, and ML-DSA internal PKI policy.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Configure `spec.configuration.pki` alongside user-provided serving certs, `additionalTrustBundle`, and a `TLSSecurityProfile` | User-provided certificates, custom CA bundles, and TLS cipher/protocol settings remain untouched by `spec.configuration.pki` reconciliation. |
| 2 | Attempt a TLS connection to an ML-DSA-configured control-plane endpoint using a client restricted to classical signature algorithms only | The TLS handshake fails cleanly with a signature/certificate verification error; the server never silently downgrades to a classical certificate. |

---

## 6. Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | **Fleet-wide NodePool rollout on HO upgrade:** Any change to `ClusterConfiguration` serialization or `hashStruct` / `configHash` can alter `hc-configuration-hash` and trigger unplanned worker NodePool rollouts across existing fleets. | High if unguarded | Critical | `GetBackwardCompatibleConfigHash` strips `PKI` unconditionally (PR `#10595`); enforce with a dedicated unit test in `support/backwardcompat/backwardcompat_test.go` and mandatory green `e2e-aws-upgrade-hypershift-operator` (`TC-UPGRD-001`) on every PKI and Go-bump PR. |
| R-02 | **Release scope and feature-gate mismatch (`TechPreviewNoUpgrade` vs `5.2` GA `Default`):** `OCPSTRAT-3843` describes Tech Preview (`v1alpha1`) while HyperShift epics target `5.2` GA (`Default`) with ML-DSA included; tests gated on the wrong feature set could silently skip in CI. | High | High | Confirm authoritative 5.2 HyperShift gate contract early (Section 2.3); record skipped e2e tests distinctly from passes and test both gate-on and gate-off paths (`TC-FUNC-001`, `TC-UPGRD-002`). |
| R-03 | **Go 1.27 build-root dependency:** `CNTRLPLANE-5278` (PR `#10625`) and all ML-DSA endpoint/node work depend on Go 1.27 (`CNTRLPLANE-5277`, PR `#10622`) and `openshift-5.2` build roots. | Medium | High | Keep PR `#10622` validated in Prow and Konflux first (`TC-TVAL-001`); rebase and execute full CI on `#10625` immediately after `#10622` merges. |
| R-04 | **ML-DSA wire size and TCP IW10 handshake overhead on dense management clusters:** ML-DSA chains (~30–50 KB, doubling under mTLS) exceed the ~14 KB TCP initial congestion window and may push tight admission webhooks (2–3s) or dense multi-HCP konnectivity links over timeout/CPU budgets (`PERFSCALE-6067`). | Medium | High | Execute `TC-NFR-001` in coordination with `PERFSCALE-6067` before GA sign-off; validate per-component classical exceptions (`TC-TVAL-002`) as a fallback for constrained endpoints. |
| R-05 | **Node bootstrap or connectivity loss during CA rotation / pruning:** RHCOS Ignition userdata embeds the ignition CA and kubeconfigs embed old roots; premature pruning or broken trust delivery can strand existing or newly scaling nodes. | Medium | Critical | Validate append-only trust bundles and cross-signing across both existing and newly scaled nodes (`TC-FUNC-006`, `TC-DEPLOY-001`) for both `Replace` and `InPlace` NodePools before enabling pruning. |
| R-06 | **Cloud STS / OIDC breakage if SA signing key leaves RSA:** Switching bound service-account signing keys away from RSA (`RS256`) would break AWS STS / Azure Workload Identity / GCP WIF consumers. | Low (guarded) | Critical | Enforce `*rsa.PrivateKey` check in `HostedClusterReconciler.serviceAccountSigningKeyBytes` and keep `certs.PrivateKey()` RSA-only (`TC-NEG-001`). |
| R-07 | **Unfinalized observability & CPPKIO scope causing rework:** Neither HyperShift's PKI status surface ([csrwng gist](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e)) nor CPPKIO break-glass policy scope (`CNTRLPLANE-5255`) is finalized yet. | Medium | Medium | Treat observability gist strictly as proposal (`TC-OPS-001`) and block GA sign-off of `TC-INTOP-001` / `TC-OPS-001` until API/architecture decisions are recorded in Jira. |

---

## 7. Approvals

| Role | Name | Date |
|---|---|---|
| Author | HyperShift Team | 2026-12-15 |
| Reviewer | | |
| Feature Owner | | |

---

## 8. Execution Governance and Readiness

### 8.1 Item Pass/Fail Criteria

- **Unit & CRD Envtest Tier (`TC-FUNC-001`–`003`, `TC-NEG-001`):** 100% pass rate with `-race`, zero `golangci-lint` / `hypershiftlinter` / `verify-crd-schema` errors, and no unintended changes to existing RSA Secrets or `hc-configuration-hash`.
- **End-to-End Functional, Interop & Upgrade Tiers (`TC-FUNC-004`–`006`, `TC-TVAL-001`–`002`, `TC-DEPLOY-001`, `TC-INTOP-001`–`002`, `TC-UPGRD-001`–`002`, `TC-OPS-001`, `TC-NEG-002`):** Every scenario passes with zero skipped assertions treated as passes; `e2e-aws-upgrade-hypershift-operator` confirms zero unplanned NodePool rollouts; GA promotion meets [openshift/enhancements#2115](https://github.com/openshift/enhancements/pull/2115) graduation gates (minimum 5 `[OCPFeatureGate:ConfigurablePKI]` tests, at least 14 runs per supported platform, >= 95% pass rate across platforms).
- **Periodic Platform Matrix & FIPS Tier (`TC-DEPLOY-002`, `TC-DEPLOY-003`):** Passing periodic results across every supported platform in the release matrix (`TC-DEPLOY-002`) and on FIPS-enabled clusters (`TC-DEPLOY-003`) are required for applicable release sign-off; any platform-specific or FIPS limitations must be explicitly documented and approved before GA.
- **Performance & Scale Tier (`TC-NFR-001`):** Quantitative latency, wire-size, and multi-HCP density results are recorded and pass thresholds agreed with `PERFSCALE-6067` (numeric bounds not yet defined in source tickets).

### 8.2 Suspension Criteria and Resumption Requirements

Testing suspends for dependent scenarios when any of the following external dependencies is unavailable:
- OpenShift `5.2` Go 1.27 build root (`OCPSTRAT-3677` / `CNTRLPLANE-5277`) or upstream Kubernetes 1.38 ML-DSA integration is broken or unavailable in CI.
- Guest-cluster operator adoption of `ConfigurablePKI` (`CNTRLPLANE-4537`: `service-ca-operator`, OLM, network) or MCO kubelet PKI fields (`CNTRLPLANE-4697`) has not landed in the `5.2` release payload (blocks `TC-FUNC-005` and `TC-INTOP-002`).
- Cloud CI platform capacity (AWS, Azure, KubeVirt, Agent, OpenStack, PowerVS) or FIPS/PERFSCALE cluster infrastructure is unavailable (blocks `TC-DEPLOY-002`, `TC-DEPLOY-003`, `TC-NFR-001`).

Testing resumes once the blocking payload, build root, or infrastructure dependency is restored and verified green in CI.

### 8.3 Test Deliverables and Readiness Tasks

**Deliverables:**
- Sanitized IEEE 829 test plan stored in `test-results-verification/plans/ocpstrat-3843.md` (and linked from `OCPSTRAT-3843` and HyperShift epics).
- Automated unit, CRD envtest, and `test/e2e/v2` suites committed in `openshift/hypershift`.
- Execution reports and sanitized evidence bundles stored under `test-results-verification/reports/` as implementation PRs merge and execute in CI.
- Component Readiness test mappings registered in [`openshift-eng/ci-test-mapping`](https://github.com/openshift-eng/ci-test-mapping).

**Readiness Tasks:**
1. Resolve open source gaps in Section 2.3 (5.2 GA vs Tech Preview gate contract, new-HC default profile, CPPKIO break-glass scope, ML-DSA parameter set, and `PERFSCALE-6067` thresholds) and assign owners to unassigned HyperShift epics.
2. Link this test plan on `OCPSTRAT-3843` and `CNTRLPLANE-5255`–`5257` / `CNTRLPLANE-37` once reviewed and committed.
3. Close immediate PR test gaps: add `PKI`-stripping unit test to `support/backwardcompat/backwardcompat_test.go` and `onUpdate` rejection tests to CRD test suites (`PR #10595`); verify green CI on `PR #10622` and `PR #10625`.
4. Implement unimplemented e2e scenarios (`TC-FUNC-004` through `TC-NEG-002`) alongside controller PRs for `CNTRLPLANE-5255`, `CNTRLPLANE-5256`, `CNTRLPLANE-5257`, and `CNTRLPLANE-37`, and register new e2e tests in `openshift-eng/ci-test-mapping`.
5. Track HyperShift user documentation in `openshift/hypershift/docs/content/` (`mkdocs.yml`) and product docs input to `OSDOCS-23263`.

### 8.4 Responsibilities, Staffing, and Schedule

- **Responsibilities:** HyperShift engineering owns API/controller implementation, unit/envtest/e2e test authoring, CI triage, and test-plan maintenance; Performance & Scale engineering collaborates on `PERFSCALE-6067` (`TC-NFR-001`); Documentation engineering collaborates on `OSDOCS-23263` (`TC-OPS-001`); Release engineering manages `openshift-5.2` payload promotion and CI build roots.
- **Staffing and Training Needs:** Engineers executing and reviewing this plan require familiarity with Go 1.27 `crypto/x509` / `crypto/mldsa` APIs, HyperShift CPO/HCCO/CPPKIO certificate lifecycles, and OpenShift CRD feature-gated envtest suites. No separate external training program is required beyond reviewing [openshift/enhancements#2115](https://github.com/openshift/enhancements/pull/2115) and HyperShift `TESTING.md`.
- **Schedule:** Target release is `openshift-5.2` (per `OCPSTRAT-3843` and HyperShift epics `CNTRLPLANE-5255`–`5257`). External PQC roadmap reference points noted in linked Jira features (`OCPSTRAT-3881` / `OCPSTRAT-4059`): ML-DSA inclusion/backport decision window in March/April 2027, PQC-capable milestone in `5.3` (Nov 2027), and federal PQC transition window closing end of 2027. Feature-specific HyperShift test execution milestones remain unscheduled until unassigned epics receive owners and PR `#10622` merges.

---

## 9. Pre-existing Verification Evidence *(OCP Extension — not part of IEEE 829)*

Author-reported verification evidence extracted from live GitHub PR descriptions as of 2026-12-15 (not independently re-executed during plan authoring):

- **PR `#10594` (`CNTRLPLANE-5268`, Merged 2026-12-15):** Approved and merged to `openshift/hypershift` `main` after passing Prow presubmits covering `ConfigurablePKI` featuregate YAML manifests and `hypershift-operator/featuregate/feature_test.go`.
- **PR `#10595` (`CNTRLPLANE-5269`, Open):** Adds upstream copy tests (`api/openshift/upstream_copies_test.go`), `hack/ocp-api-gen` unit tests, and HC/HCP CRD envtest suites; Prow and Konflux checks are currently pending.
- **PR `#10622` (`CNTRLPLANE-5277`, Open):** Author reported passing local `make lint`, `make staticcheck`, `make vet`, `make test-linter`, `make verify-api-deps`, `make verify-docs-nav`, `make verify-tekton-pipeline-pairs`, `make cpo-container-sync`, `make verify-quick`, `make verify-commit-layout`, `make run-gitlint`, `go test -mod=vendor` across touched packages, `go test -mod=vendor -c -o /dev/null -tags=e2e ./test/e2e`, and `make product-cli-release` (all 9 OS/ARCH targets). Prow e2e (including `e2e-aws-upgrade-hypershift-operator`) and Konflux image builds are not yet verified.
- **PR `#10625` (`CNTRLPLANE-5278`, Open Draft):** Before the rebase onto `main`, the author reported passing local `go test -race -count=1 -timeout=30m ./...`, touched-package `-race` tests, `make test-e2ev2-unit`, `test/e2e/v2/util/mirrorregistry` (with and without `-tags=e2ev2`), compilation across `./...`, `e2e`, `e2ev2`, and `integration` build tags, `golangci-lint` (0 issues across default, `e2e`, and `e2ev2` tags), and `make verify-quick`. Those results apply to the earlier stack. Repeat validation on the current certificate PR after the Go 1.27 bump is available.

---

## 10. Appendix: Deferred Scenarios and Re-key Traceability *(OCP Extension — not part of IEEE 829)*

The following scenarios belong to dependent features (`OCPSTRAT-4059`, `OCPSTRAT-4060`, `OCPSTRAT-3907`, `CNTRLPLANE-5258`) or unapproved proposals and are intentionally deferred out of `OCPSTRAT-3843` acceptance testing:

| ID | Scenario | Traceability | Estimated Effort | Value | Why Deferred | Status |
|---|---|---|---|---|---|---|
| TC-DEFER-001 | Declarative opt-in ML-DSA re-key state machine (`None → Migrating → Complete`) for existing HostedClusters | `CNTRLPLANE-5258`, `OCPSTRAT-4060`, `OCPSTRAT-4059` | High | High | Owned by `OCPSTRAT-4060` (automated upgrade-time re-key); depends on `CNTRLPLANE-37` rotation engine and `CNTRLPLANE-5257` node delivery | Not started |
| TC-DEFER-002 | Re-key fault injection, halt/resume across CPO restarts and HO upgrades, and concurrent management-cluster throttling | `CNTRLPLANE-5258`, `OCPSTRAT-4060` | High | High | Part of `CNTRLPLANE-5258` migration controller; out of scope for `OCPSTRAT-3843` | Not started |
| TC-DEFER-003 | Admin-configured HostedCluster PKI upgrade gate blocking non-compliant `spec.release` transitions | `CNTRLPLANE-5258`, `OCPSTRAT-3907` | Medium | High | Owned by `OCPSTRAT-3907` / `CNTRLPLANE-5258`; not part of `OCPSTRAT-3843` | Not started |
| TC-DEFER-004 | `ControlPlanePKI` summary CRD, rolled-up metrics, and filtered guest-side `pki.openshift.io/v1` projection | [csrwng gist](https://gist.github.com/csrwng/1f98e6b3bbd9556fe340eb0a29f33b5e), [openshift/api#3233](https://github.com/openshift/api/pull/3233) | Medium | Medium | Unapproved design proposal as of 2026-12-15; promote into `TC-OPS-001` or dedicated cases only if accepted | Proposal only |

<!--
plan_version: 1
generated_at: 2026-12-15T00:00:00Z
jira_key: OCPSTRAT-3843
jira_status: In Progress
scenario_count: 19
scenarios_by_tier:
  unit: 4
  integration: 0
  e2e-serial: 3
  e2e-parallel: 9
  e2e-periodic: 3
coverage:
  covered: 1
  partial: 5
  gap: 13
  preliminary: 0
core_component: true
feature_gate: ConfigurablePKI
-->

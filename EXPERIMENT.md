# EntropyOps — An Experiment in System Physics

**This is an active experiment. We are testing whether thermodynamic mathematics
can describe, predict, and explain the behavior of real computing infrastructure.**

If you run this and something does not match reality — a regime classification that
seems wrong, a prediction that fires too early or too late, a layer that does not
capture what you expect — that feedback is the point. We want to know.

---

## What We Are Testing

The central claim of this project is that a production system under stress behaves
like a physical system approaching thermodynamic criticality. That claim is either
true, partially true, or false depending on real infrastructure — and synthetic data
can only take the validation so far.

We are testing three specific hypotheses:

**Hypothesis 1 — Entropy predicts failure before thresholds**
Shannon entropy computed across a layer's indicators rises measurably before any
individual metric crosses a conventional alert threshold. The system's disorder
increases before the symptom is obvious.

**Hypothesis 2 — Cooling capacity models real resilience**
A system's ability to absorb disorder follows `C = α / (1 + β‖x‖)` — a function
of its current load norm. As load increases, resilience falls nonlinearly. This
formula should correlate with actual incident severity.

**Hypothesis 3 — R = H − C predicts regime transitions**
The gap `R = Entropy − Cooling` predicts the system's phase: stable, transitioning,
degraded, or critical — using fixed thresholds (Θ₁ = −0.10, Θ₂ = 0.15, Θ₃ = 0.35).
These thresholds are currently human-authored and are the most falsifiable part of
the model. Whether they hold across different infrastructure types is unknown.

---

## The Mathematics in the Code

This is the actual implementation. Nothing is abstracted away.

### Shannon Entropy

```
H = -∑ pₖ · log(pₖ)     where pₖ = |xₖ| / ∑|xⱼ|
```

Computed over the indicator set for a physics layer. Normalized to [0, 1] by dividing
by log(n) where n is the number of indicators. When all indicators are equal (uniform
distribution), entropy is 1 — maximum disorder. When one indicator dominates (concentrated
disorder), entropy is lower.

**What this means in practice:** a system with many subsystems failing equally shows
higher entropy than one with a single dominant failure. This should affect how you
read the heatmap.

### Cooling Capacity

```
C = α / (1 + β‖x‖₂)
```

Where `‖x‖₂` is the L2 norm of the indicator vector and `α`, `β` are layer-specific
parameters. Current calibration:

| Layer | α (resilience) | β (load sensitivity) |
|---|---|---|
| `hardware` | 0.85 | 1.8 |
| `application` | 0.80 | 2.0 |
| `network` | 0.82 | 1.6 |
| `security` | 0.70 | 2.2 |
| `observability` | 0.82 | 1.4 |
| `governance` | 0.75 | 1.6 |
| `human` | 0.70 | 2.5 |
| `economic` | 0.78 | 1.5 |
| `data` | 0.80 | 1.8 |
| `model` | 0.72 | 2.0 |
| `agent` | 0.75 | 1.5 |
| `orchestration` | 0.78 | 1.7 |
| `hypervisor` | 0.80 | 2.0 |

**These values are our current best estimate.** They are the most human-authored
part of the model and the most important to validate. If your `security` layer
consistently over-fires or `hardware` consistently under-fires, the α/β values
for that layer are wrong for your infrastructure.

### Regime Classification

```
R = H − C

R < −0.10          → stable
−0.10 ≤ R < 0.15   → transitioning
0.15 ≤ R < 0.35    → degraded
R ≥ 0.35           → critical
```

Phase continuity is enforced — the engine cannot jump from stable directly to critical.
Transitions move at most one step per cycle.

### Recurrence

```
ρₜ = γ · ρₜ₋₁ + (1 − γ) · f(regimeₜ)     γ = 0.92
```

An exponentially weighted memory of regime state. Tells you whether the system
keeps returning to stressed states rather than recovering cleanly.

---

## The 16 Physics Layers

Each layer is a distinct computational domain. Each has its own indicator set,
its own α/β cooling calibration, and its own composite indicators. The claim is
that each domain's internal disorder can be measured independently and that
cross-layer causality can be traced.

| # | Layer | Domain | Key Indicators |
|---|---|---|---|
| 1 | `hardware` | Physical device health | thermal entropy, I/O contention, disk error pressure, rebuild pressure |
| 2 | `hypervisor` | Virtualization overhead | CPU steal, balloon pressure, memory overcommit, migration churn |
| 3 | `network` | Network path quality | latency entropy, congestion, packet loss, jitter, topology cascade pressure |
| 4 | `network_outage` | External path / ISP / CDN | ISP/ASN drift, CDN PoP degradation, DNS entropy, synthetic assertion failures |
| 5 | `data` | Storage and data integrity | data entropy, drift, decay, schema instability, contamination, staleness |
| 6 | `model` | ML model health | embedding drift, activation collapse, overfitting index, inference regime pressure |
| 7 | `application` | Service-level behavior | latency variance, retry amplification, queue pressure, concurrency saturation |
| 8 | `agent` | Automation and AI agents | decision instability, automation conflicts, retry loops, guardrail bypass risk |
| 9 | `orchestration` | Cluster scheduling | schedule churn, placement instability, autoscale oscillation, capacity fragmentation |
| 10 | `observability` | Telemetry pipeline health | telemetry loss, sampling instability, trace gap rate, pipeline backlog |
| 11 | `security` | Security posture | supply chain risk, unauthorized changes, policy drift, anomaly density, injection pressure |
| 12 | `governance` | Policy and audit integrity | policy violation rate, approval bypass, control drift, audit gap rate |
| 13 | `economic` | Cost and budget dynamics | cost entropy, runaway spike risk, waste ratio, marginal cost pressure |
| 14 | `human` | Operator cognitive load | cognitive load, alert fatigue, decision fatigue, coordination overhead, pager burden |
| 15 | `frontend_rum` | Browser / user experience | FCP variance, LCP entropy, CLS pressure, JS error rate, fetch failure rate |
| 16 | `ai` | AI workload infrastructure | GPU queue depth, inference latency variance, model serving entropy |

**The layer definitions are hypotheses.** Whether `human` layer indicators actually
predict incident escalation, or whether `economic` entropy precedes cost overruns,
requires real data to validate.

---

## What We Need Testers to Do

### 1. Run it on infrastructure you know well

The experiment requires systems where you can check the physics output against
ground truth — incidents you know happened, failures you can verify.

```bash
# macOS / Linux
curl -LO https://github.com/xiapal-0000/entropyops/releases/latest/download/entropyops-$(uname -s | tr A-Z a-z)-$(uname -m)
chmod +x entropyops-*
./entropyops-*
```

Open `http://localhost:8000` — the physics engine starts immediately on your local machine.

### 2. Use the Incident Capture form

After an incident (or during one), navigate to:

```
http://localhost:8000/validation/capture
```

This walks you through a structured annotation: what happened, what your conventional
tools said, what the physics engine showed at the time. It fetches the physics history
automatically and generates a downloadable JSON fixture.

### 3. Answer the four core validation questions

For each incident you capture, we want to know:

- **Did the physics regime change before your alerting tool fired?**
  If yes by how many minutes — that lead time is the core claim being tested.

- **Did the physics layer match the actual root cause layer?**
  E.g., if the root cause was a saturated DB volume (`data` layer), did `data` entropy
  lead `application` entropy in the timeline?

- **If your tool recommended a fix, was the recommendation structurally correct?**
  E.g., "scale out" during a retry storm may have worsened things. Did the physics
  signal indicate amplification rather than capacity shortage?

- **Did R = H − C track the incident arc?**
  Did R rise going into the incident and fall during recovery? If it did not, the
  regime thresholds may need adjustment for your environment.

### 4. Tell us what the layers get wrong

The most valuable feedback is a specific case where a layer's output does not match
your understanding of what was happening. A `hardware` layer showing `stable` during
a disk rebuild, a `human` layer staying low during a multi-hour SEV-1, an `economic`
layer not responding to a cost spike — these are calibration failures and they need
real data to fix.

---

## What Is Known to Be Imperfect

We are not claiming the model is complete. These are the known open questions:

**The α/β parameters are hand-calibrated.** They were derived by reasoning about
what "reasonable" behavior should look like, not by fitting to a labelled incident
dataset. Self-calibration from real data is planned but not implemented.

**The regime thresholds (Θ₁, Θ₂, Θ₃) may not generalize.** The current values
work well on the systems we have tested against. Whether they hold for high-cardinality
microservice environments, bare-metal HPC clusters, or latency-sensitive trading
systems is untested.

**The `human`, `economic`, and `governance` layers are the least validated.**
The indicators for cognitive load, cost entropy, and policy drift are reasonable
constructions but have the least empirical backing. They are the layers most likely
to need redesign.

**Cross-layer causality confidence scores are not yet trained.** The causal chain
engine uses topology and timing to infer confidence, but without a labelled ground
truth dataset, these scores are estimates.

---

## How to Contribute Observations

You do not need to write code to contribute. The most useful contribution is a
documented observation in this format:

```
Environment:   [cloud/bare-metal/vm/container]
Infrastructure: [microservices/monolith/database/network/mixed]
Incident type: [OOM / throttle / network / cascade / silent degradation / other]
Physics layer:  [which layer fired / which was quiet]
Expected:      [what you expected the physics to show]
Observed:      [what it actually showed]
R at peak:     [the gap value when things were worst]
Lead time:     [minutes before conventional alert, if any]
```

Open an issue or discussion at `github.com/xiapal-0000/entropyops`.

---

## Running the Validation Test Suite

The validation tests compare the physics engine directly against a conventional
threshold-based oracle on five incident scenarios:

```bash
cd entropyops_tests
pytest tests/validation/ -v
```

These tests are the formal expression of the hypotheses above. They pass today on
synthetic data. The goal is to make them pass on real recorded incidents.

---

*This is research-grade software in active development.*
*The physics is real. Whether it generalizes is what we are here to find out.*

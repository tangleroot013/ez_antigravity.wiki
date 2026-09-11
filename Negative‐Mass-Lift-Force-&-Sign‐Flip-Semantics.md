Negative-Mass Lift Force & Sign-Flip Semantics

Status: Accepted

Date: 2026-09-11

Context

During workspace stabilization and audit of ez_antigravity, an untracked legacy test file (tests/test_grav_engine.py) was found asserting a doubled force value ($2 \cdot m \cdot \text{STANDARD\_G}$, leftover from an early prototype combining buoyant displacement with mass inversion) based on flat STANDARD_G.

Specifically, it was unclear whether negative mass should:

Produce standard vector inversion derived from first principles:

$$F = m \cdot g_{\text{local}}$$

Apply an artificial multiplier or flat surface constant (STANDARD_G), as asserted in the unversioned legacy test file.

Additionally, as documented in [ADR-001](https://github.com/tangleroot013/ez_antigravity/wiki/ADR-001-Altitude-Dependent-Gravity.md), the legacy test suite mixed flat surface-level gravity constants with altitude-dependent calculations, causing assertion drift across different modules.

Decision

Adopt First-Principles Sign Semantics:

calculate_lift_force() explicitly uses the local gravitational acceleration derived in ADR-001:

$$F = m \cdot g_{\text{local}} = \frac{G \cdot M \cdot m}{(R_{\text{earth}} + h)^2}$$

where $m$ retains its physical sign, and positive force $F$ represents upward (anti-gravitational) lift when $m < 0$.

Repository Remediation & Deprecation:

The legacy test tests/test_grav_engine.py (which enforced the outdated doubled-value assertion) and redundant tests/test_telemetry.py were formally deprecated and removed in commit df61993.

Canonical Suite Enforcement:

All active unit tests in tests/ now evaluate lift against local_gravity() rather than legacy STANDARD_G assumptions.

Rationale

The doubled-force assertion in test_grav_engine.py was an artifact of an early prototype combining static buoyancy vectors with mass inversion without documented physical justification. Adopting strict vector inversion ensures work-energy theorems and orbital dynamics calculations remain consistent across the engine. Retaining unversioned legacy behavior caused friction for contributors and violated mathematical consistency with calculate_orbital_velocity().

Consequences

Legacy files tests/test_grav_engine.py and tests/test_telemetry.py have been purged from the active repository (commit df61993).

Negative-mass force calculations remain strictly deterministic and consistent with the inverse-square model established in ADR-001.

CI regression test suites pass without needing legacy fallback flags or unversioned overrides.

Related

[ADR-001: Altitude-Dependent Gravity (Inverse-Square), Not Flat STANDARD_G](https://github.com/tangleroot013/ez_antigravity/wiki/ADR-001-Altitude-Dependent-Gravity.md)
<h1 data-pm-slice="1 1 []">ez_antigravity</h1><p>A lightweight, zero-dependency Python physics engine simulating gravitational lift, orbital velocity, and thermal-cutoff safety behavior for a hypothetical anti-gravity coil system. Built as a clean reference implementation of inverse-square gravity, sign-based negative-mass modeling, and failsafe thermal state machines — useful as a teaching tool, a test-driven-development case study, or a foundation for game physics simulations.</p><h2>Key Features</h2><ul><li><p><strong>Inverse-Square Gravity Calculation</strong> — Lift force is evaluated dynamically via Newton's gravitational law <math-inline data-math="F = \frac{G \cdot M \cdot m}{r^2}">$F = \frac{G \cdot M \cdot m}{r^2}$</math-inline> at any given altitude, rather than using a fixed surface-level acceleration constant.</p></li><li><p><strong>Negative-Mass Dynamics</strong> — Sign-flip semantics adhering strictly to the equivalence principle (<math-inline data-math="F = -\vert{}m\vert{} \cdot g_{\text{local}}">$F = -\vert{}m\vert{} \cdot g_{\text{local}}$</math-inline>), preserving true physical sign reversal without arbitrary scaling multipliers.</p></li><li><p><strong>Thermal Safety Cutoff Failsafe</strong> — An integrated coil-temperature state machine that force-disables lift and grounds altitude when crossing a critical thermal threshold (<math-inline data-math="T \ge 100.0^\circ\text{C}">$T \ge 100.0^\circ\text{C}$</math-inline>).</p></li><li><p><strong>Orbital Velocity Estimation</strong> — Calculates required circular orbit speeds at specified altitudes using the fundamental vis-viva relation.</p></li><li><p><strong>Pure Standard Library</strong> — Requires zero external dependencies (uses Python's native <code>math</code> module).</p></li><li><p><strong>100% Test-Driven Design</strong> — Fully validated through explicit <code>pytest</code> contract testing for all public methods and edge cases.</p></li></ul><h2>Installation</h2><p>Clone the repository and set up a virtual environment:</p><pre><code>git clone https://github.com/tangleroot013/ez_antigravity.git
cd ez_antigravity
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
</code></pre><h2>Quick Start</h2><pre><code>from ez_grav import GravEngine

# Initialize the engine for a 70 kg payload
engine = GravEngine(mass_kg=70.0)

# Set altitude to Low Earth Orbit (400,000 meters / 400 km above Earth's surface)
engine.state.altitude_m = 400_000.0

# Calculate inverse-square gravitational force at 400 km altitude
lift_force = engine.calculate_lift_force()
print(f"Gravitational force: {lift_force:.2f} N")

# Calculate circular orbital velocity at 400 km
v_orbit = engine.calculate_orbital_velocity(altitude_km=400.0)
print(f"Orbital velocity: {v_orbit:.2f} m/s")

# Retrieve state snapshot
print(engine.get_telemetry())
</code></pre><h3>Negative-Mass Mode</h3><pre><code># Toggle negative-mass behavior (sign-flipped force vector)
engine.toggle_negative_mass(True)
print(f"Negative mass force: {engine.calculate_lift_force():.2f} N")
</code></pre><h3>Thermal Cutoff Failsafe</h3><pre><code>from ez_grav import PhysicsState

# Initialize state near critical thermal threshold
state = PhysicsState(coil_temp_c=99.5, altitude_m=1000.0, zero_g_mode=True)

# Advance thermal simulation by 1.0 second
logs = state.tick(dt=1.0)

# State changes after critical threshold reached:
# state.coil_temp_c  -&gt; 99.0 C
# state.altitude_m   -&gt; 0.0 m (forced grounding)
# state.zero_g_mode  -&gt; False
# logs               -&gt; ["EMERGENCY AUTO-CUTOFF: Temperature critical"]
</code></pre><h2>API Reference</h2><h3><code>PhysicsState</code></h3><p>Represents the mutable physical and thermal state of the simulation.</p>
Method / Property | Signature & Types | Description
-- | -- | --
__init__() | (mass_kg: float = 70.0, altitude_m: float = 0.0, coil_temp_c: float = 20.0, ambient_temp_c: float = 20.0, cooling_rate: float = 1.0, zero_g_mode: bool = False, negative_mass: bool = False) | Initializes simulation state with default physical parameters.
tick() | (dt: float = 1.0) -> list[str] | Advances thermal state by dt seconds. Returns diagnostic logs during thermal cutoff events.

<h2>Design Rationale</h2><ol><li><p><strong>Inverse-Square Dynamics vs. Constant Surface Acceleration (</strong><math-inline data-math="g">$g$</math-inline><strong>)</strong></p><p>Standard surface gravity (<math-inline data-math="g \approx 9.80665 \text{ m/s}^2">$g \approx 9.80665 \text{ m/s}^2$</math-inline>) is an empirical constant that does not yield exact mathematical identity when computed from rounded values of <math-inline data-math="G">$G$</math-inline>, <math-inline data-math="M">$M$</math-inline>, and <math-inline data-math="R">$R$</math-inline>. Utilizing dynamic evaluation via <math-inline data-math="g_{\text{local}} = \frac{G \cdot M}{r^2}">$g_{\text{local}} = \frac{G \cdot M}{r^2}$</math-inline> ensures numerical self-consistency across changing altitudes.</p></li><li><p><strong>Negative-Mass Modeling and the Equivalence Principle</strong></p><p>In standard gravitational physics literature, hypothetical negative mass obeys sign inversion for both gravitational and inertial mass (<math-inline data-math="F = -\vert{}m\vert{} \cdot g_{\text{local}}">$F = -\vert{}m\vert{} \cdot g_{\text{local}}$</math-inline>). The engine intentionally avoids arbitrary scaling factors to remain faithful to theoretical formulations.</p></li><li><p><strong>Order of Operations in Thermal Tick</strong></p><p>The state machine checks temperature thresholds prior to applying ambient cooling during each execution of <code>tick()</code>. Evaluating after cooling would risk masking critical overheating states within the same time step <math-inline data-math="\Delta t">$\Delta t$</math-inline>, failing to trip the safety interlock.</p></li></ol><h2>Testing</h2><p>Run the full unit test suite with verbose output:</p><pre><code>python -m pytest -v
</code></pre><p>Tests are configured via <code>pytest.ini</code> (<code>testpaths = src tests</code>, <code>pythonpath = src</code>). The suite verifies state initialization, force equations, sign inversions, orbital calculations, and thermal failsafe triggers. Run <code>pytest --cov=src</code> to check code coverage.</p><h2>Roadmap</h2><ul><li><p>[ ] Abstract celestial bodies (<code>CelestialBody</code> base class for Moon, Mars, custom bodies).</p></li><li><p>[ ] Decouple pure mathematical physics equations into a standalone <code>physics.py</code> module.</p></li><li><p>[ ] Add configurable thermal shutdown policy handlers.</p></li><li><p>[ ] Package for PyPI distribution (<code>pyproject.toml</code> configuration).</p></li><li><p>[ ] Integrate property-based testing via <code>Hypothesis</code> for mathematical invariants.</p></li></ul><h2>Contributing</h2><p>Contributions, bug reports, and enhancements are welcome! Please ensure all pytest specs pass and code adheres to formatting (e.g., <code>black</code>, <code>flake8</code>) and type checking standards (<code>mypy</code>) before opening a pull request.</p><h2>License</h2><p>Distributed under the terms specified in <a href="LICENSE" title="null">LICENSE</a>.</p>ez_antigravity

A lightweight, zero-dependency Python physics engine simulating gravitational lift, orbital velocity, and thermal-cutoff safety behavior for a hypothetical anti-gravity coil system. Built as a clean reference implementation of inverse-square gravity, sign-based negative-mass modeling, and failsafe thermal state machines — useful as a teaching tool, a test-driven-development case study, or a foundation for game physics simulations.

Key Features

Inverse-Square Gravity Calculation — Lift force is evaluated dynamically via Newton's gravitational law $F = \frac{G \cdot M \cdot m}{r^2}$ at any given altitude, rather than using a fixed surface-level acceleration constant.

Negative-Mass Dynamics — Sign-flip semantics adhering strictly to the equivalence principle ($F = -\vert{}m\vert{} \cdot g_{\text{local}}$), preserving true physical sign reversal without arbitrary scaling multipliers.

Thermal Safety Cutoff Failsafe — An integrated coil-temperature state machine that force-disables lift and grounds altitude when crossing a critical thermal threshold ($T \ge 100.0^\circ\text{C}$).

Orbital Velocity Estimation — Calculates required circular orbit speeds at specified altitudes using the fundamental vis-viva relation.

Pure Standard Library — Requires zero external dependencies (uses Python's native math module).

100% Test-Driven Design — Fully validated through explicit pytest contract testing for all public methods and edge cases.

Installation

Clone the repository and set up a virtual environment:

git clone https://github.com/tangleroot013/ez_antigravity.git
cd ez_antigravity
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt


Quick Start

from ez_grav import GravEngine

# Initialize the engine for a 70 kg payload
engine = GravEngine(mass_kg=70.0)

# Set altitude to Low Earth Orbit (400,000 meters / 400 km above Earth's surface)
engine.state.altitude_m = 400_000.0

# Calculate inverse-square gravitational force at 400 km altitude
lift_force = engine.calculate_lift_force()
print(f"Gravitational force: {lift_force:.2f} N")

# Calculate circular orbital velocity at 400 km
v_orbit = engine.calculate_orbital_velocity(altitude_km=400.0)
print(f"Orbital velocity: {v_orbit:.2f} m/s")

# Retrieve state snapshot
print(engine.get_telemetry())


Negative-Mass Mode

# Toggle negative-mass behavior (sign-flipped force vector)
engine.toggle_negative_mass(True)
print(f"Negative mass force: {engine.calculate_lift_force():.2f} N")


Thermal Cutoff Failsafe

from ez_grav import PhysicsState

# Initialize state near critical thermal threshold
state = PhysicsState(coil_temp_c=99.5, altitude_m=1000.0, zero_g_mode=True)

# Advance thermal simulation by 1.0 second
logs = state.tick(dt=1.0)

# State changes after critical threshold reached:
# state.coil_temp_c  -> 99.0 C
# state.altitude_m   -> 0.0 m (forced grounding)
# state.zero_g_mode  -> False
# logs               -> ["EMERGENCY AUTO-CUTOFF: Temperature critical"]


API Reference

PhysicsState

Represents the mutable physical and thermal state of the simulation.

Method / Property

Signature & Types

Description

__init__()

(mass_kg: float = 70.0, altitude_m: float = 0.0, coil_temp_c: float = 20.0, ambient_temp_c: float = 20.0, cooling_rate: float = 1.0, zero_g_mode: bool = False, negative_mass: bool = False)

Initializes simulation state with default physical parameters.

tick()

(dt: float = 1.0) -> list[str]

Advances thermal state by dt seconds. Returns diagnostic logs during thermal cutoff events.

GravEngine

Primary interface wrapping a PhysicsState object to compute physics calculations.

Method

Signature & Types

Description

toggle_negative_mass()

(flag: bool) -> None

Sets or clears the negative-mass state flag.

local_gravity()

() -> float

Computes local gravitational acceleration $g_{\text{local}} = \frac{G \cdot M}{r^2}$ at current altitude, where $r = \text{EARTH\_RADIUS} + \text{altitude\_m}$ ($\text{m/s}^2$).

calculate_lift_force()

() -> float

Returns gravitational force at altitude. Returns $0.0\text{ N}$ if grounded or zero-g mode is active. Sign-flipped if negative mass is enabled.

get_lift_force()

() -> float

Alias for calculate_lift_force().

calculate_orbital_velocity()

(altitude_km: float) -> float

Calculates circular orbital velocity at specified altitude in $\text{m/s}$.

get_telemetry()

() -> str

Generates a formatted multi-line snapshot of engine state.

Physical Constants

Constant

Raw Value

LaTeX Notation

Description

G_CONST

6.67430e-11

$6.67430 \times 10^{-11} \text{ m}^3\text{kg}^{-1}\text{s}^{-2}$

Newtonian Gravitational Constant

EARTH_MASS

5.972e24

$5.972 \times 10^{24} \text{ kg}$

Standard mass of Earth

EARTH_RADIUS

6371000.0

$6.371 \times 10^{6} \text{ m}$

Nominal mean radius of Earth

STANDARD_G

9.80665

$9.80665 \text{ m/s}^2$

Standard surface gravity reference acceleration

Design Rationale

Inverse-Square Dynamics vs. Constant Surface Acceleration ($g$)

Standard surface gravity ($g \approx 9.80665 \text{ m/s}^2$) is an empirical constant that does not yield exact mathematical identity when computed from rounded values of $G$, $M$, and $R$. Utilizing dynamic evaluation via $g_{\text{local}} = \frac{G \cdot M}{r^2}$ ensures numerical self-consistency across changing altitudes.

Negative-Mass Modeling and the Equivalence Principle

In standard gravitational physics literature, hypothetical negative mass obeys sign inversion for both gravitational and inertial mass ($F = -\vert{}m\vert{} \cdot g_{\text{local}}$). The engine intentionally avoids arbitrary scaling factors to remain faithful to theoretical formulations.

Order of Operations in Thermal Tick

The state machine checks temperature thresholds prior to applying ambient cooling during each execution of tick(). Evaluating after cooling would risk masking critical overheating states within the same time step $\Delta t$, failing to trip the safety interlock.

Testing

Run the full unit test suite with verbose output:

python -m pytest -v


Tests are configured via pytest.ini (testpaths = src tests, pythonpath = src). The suite verifies state initialization, force equations, sign inversions, orbital calculations, and thermal failsafe triggers. Run pytest --cov=src to check code coverage.

Roadmap

[ ] Abstract celestial bodies (CelestialBody base class for Moon, Mars, custom bodies).

[ ] Decouple pure mathematical physics equations into a standalone physics.py module.

[ ] Add configurable thermal shutdown policy handlers.

[ ] Package for PyPI distribution (pyproject.toml configuration).

[ ] Integrate property-based testing via Hypothesis for mathematical invariants.

Contributing

Contributions, bug reports, and enhancements are welcome! Please ensure all pytest specs pass and code adheres to formatting (e.g., black, flake8) and type checking standards (mypy) before opening a pull request.

License

Distributed under the terms specified in [LICENSE](https://github.com/tangleroot013/ez_antigravity/wiki/LICENSE).
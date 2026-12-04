# KINETIQ — Interactive 2D Physics Simulation & Learning Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-kinetiq--ashy.vercel.app-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://kinetiq-ashy.vercel.app/)
[![C++17](https://img.shields.io/badge/Physics%20Engine-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](backend/)
[![WebAssembly](https://img.shields.io/badge/Runtime-WebAssembly%20(Emscripten)-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)](docs/WASM_API.md)
[![React 19](https://img.shields.io/badge/Frontend-React%2019%20%2B%20TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black)](frontend/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS%204-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](frontend/)

**KINETIQ** is a browser-based 2D physics simulation and interactive learning platform powered by a **C++17 physics engine** compiled to **WebAssembly** (`physics_engine.wasm`) and paired with a **React 19 + TypeScript** laboratory interface.

**Live Application:** [https://kinetiq-ashy.vercel.app/](https://kinetiq-ashy.vercel.app/)

[![KINETIQ Dashboard](docs/screenshots/01-dashboard.png)](https://kinetiq-ashy.vercel.app/)

> **Zero JavaScript Physics:** The hero canvas on the Dashboard runs the real compiled C++ WebAssembly engine—launching three simultaneous projectiles (`62°`, `42°`, and `18°` under `g = 9.8 m/s²`) and streaming live state snapshots to React at 60 FPS.

---

## Table of Contents

- [Core Capabilities](#core-capabilities)
- [Simulation Lab Modules (9 Labs)](#simulation-lab-modules-9-labs)
- [Guided Experiments, Analytics & Formula Library](#guided-experiments-analytics--formula-library)
- [Screenshots Gallery](#screenshots-gallery)
- [System Architecture](#system-architecture)
- [Object-Oriented Design](#object-oriented-design)
- [Tech Stack](#tech-stack)
- [Installation & Local Setup](#installation--local-setup)
- [Testing & Verification](#testing--verification)
- [Project Structure](#project-structure)
- [Known Limitations & Future Scope](#known-limitations--future-scope)

---

## Core Capabilities

- **True C++ WebAssembly Computation:** All numerical integration, collision impulses, rigid-body inertia, damping regimes, and analytic formula benchmarks execute inside the C++17 engine. TypeScript handles rendering, unit formatting, and user controls.
- **9 Interactive Simulation Modules:** A multi-body 2D Sandbox plus 8 dedicated physics labs covering kinematics, oscillations, friction, momentum, circular motion, and rotational dynamics.
- **Real-Time Free-Body Diagrams (FBDs):** Live vector overlays for weight ($mg$), normal force ($N$), static/kinetic friction ($f_s, f_k$), spring force ($-kx$), damping force ($-cv$), tension ($T$), applied forces, and resultant vectors ($\Sigma ec{F}$) in a consistent $+x$ right, $+y$ up coordinate system.
- **5 Guided Experiments + PDF Lab Reports:** Step-by-step verification labs comparing theoretical formulas against live simulation measurements, complete with `localStorage` observation tables, conclusion notes, and client-side **PDF report generation** (`jsPDF`).
- **10 Newton's-Law Demonstrations:** Interactive sandbox presets demonstrating Inertia, $F = ma$, Action & Reaction, Free Fall, Parabolic Trajectory, Unequal Mass Impact, and Kinetic Energy with live variable substitution.
- **Telemetry Analytics & CSV Export:** Synchronized kinematic and energy plots across time windows (`10 s` / `30 s`) with one-click **CSV export** including SI units in headers.
- **37-Equation Physics Concepts Library:** Searchable reference hub detailing physical meaning, usage guidelines, variable units, and dimensional analysis (e.g., $[LT^{-1}]$).

---

## Simulation Lab Modules (9 Labs)

Access all nine interactive simulations under `/lab` (with keyboard shortcuts: `Space` Play/Pause, `N` Single Step, `R` Reset):

| Module | Route | Physics & Numerical Features |
| :--- | :--- | :--- |
| **1. Sandbox** | `/lab` | Spawn dynamic or static **Circles, Rectangles, and Triangles** with custom mass, size, position, and initial velocity. Configure global gravity ($g$), friction ($\mu$), timestep ($\Delta t$), and restitution ($e$); toggle velocity/force vectors and motion trails; inspect live kinematics, forces, and KE/PE/mechanical energy; load 5 ready-made scenes. |
| **2. Projectile Motion** | `/lab/projectile` | Adjust launch speed, angle, height, mass, and planetary gravity presets (**Earth, Moon, Mars, Jupiter**). Overlays the **Simulated path** (Velocity Verlet) against the **Predicted path** alongside live equation substitution for $T = rac{2u\sin	heta}{g}$, $H = rac{u^2\sin^2	heta}{2g}$, and $R = rac{u^2\sin 2	heta}{g}$. |
| **3. Spring-Mass (SHM)** | `/lab/shm` | Symplectic Velocity Verlet oscillator solving $F = -kx$, $T = 2\pi\sqrt{m/k}$, and $\omega = \sqrt{k/m}$ with real-time kinetic-to-spring potential energy exchange and free-body force vectors. |
| **4. Damped Oscillation** | `/lab/dhm` | RK4-integrated spring-mass-damper ($m x'' + c x' + k x = 0$) with automatic regime detection (**Underdamped $\zeta < 1$**, **Critically Damped**, **Overdamped**), critical damping ($c_c = 2\sqrt{km}$), damped frequency ($\omega_d$), dashpot animation, and 4 synchronized plots ($x, v, a, F$). |
| **5. Pendulum** | `/lab/pendulum` | Solves the full **nonlinear** equation $	heta'' = -(g/L)\sin	heta$ via 4th-order Runge-Kutta (up to $\pm 170^\circ$), comparing the small-angle approximation ($T_0 = 2\pi\sqrt{L/g}$) against the exact elliptic-integral period $T = 4\sqrt{L/g}\,K(\sin	heta_0/2)$ and live rod tension. |
| **6. Inclined Plane** | `/lab/incline` | Models Coulomb stick/slip friction ($f \le \mu_s N$ vs. $f_k = \mu_k N$), critical angle ($	an	heta_c = \mu_s$), weight component decomposition, applied up-slope forces, work done, and mechanical energy dissipated as heat. |
| **7. Collisions** | `/lab/collision` | 1D momentum and restitution ($e$) laboratory with **Elastic** ($e=1$), **Inelastic**, and **Sticky** ($e=0$) presets, kinetic energy loss ($\Delta KE = rac{1}{2}\mu(1-e^2)v_{	ext{rel}}^2$), momentum plots ($p_1, p_2, p_{	ext{total}}$), and a `Before / After / Formula` table. |
| **8. Circular Motion** | `/lab/circular` | Uniform and angularly accelerated ($lpha 
eq 0$) circular motion computing tangential velocity ($v$), centripetal acceleration ($a_c = v^2/r$), centripetal force ($F_c = m a_c$), period ($T$), and frequency ($f$) across `Angular`, `Linear`, and `Force` chart tabs. |
| **9. Rotational Dynamics** | `/lab/rotational` | Rigid-body torque and angular momentum lab supporting **7 body geometries** (*Solid disc, Solid cylinder, Solid sphere, Hollow sphere, Thin ring, Thin rod (centre), Thin rod (end)*), computing moment of inertia ($I$), net torque ($	au = rF\sin	heta$), angular acceleration ($lpha = 	au/I$), angular momentum ($L$), rotational KE, and power ($P = 	au\omega$). |

---

## Guided Experiments, Analytics & Formula Library

- **Guided Experiments (`/experiments`):**
  1. *Projectile Motion Verification* — Verify $T$, $H$, and $R$ across launch angles and planetary gravities.
  2. *Conservation of Mechanical Energy* — Track $E = KE + PE$ on a frictionless pendulum with `<0.0001%` RK4 energy drift.
  3. *Elastic and Inelastic Collision* — Verify momentum conservation and $\Delta KE$ across restitution coefficients.
  4. *Simple Harmonic Motion* — Measure oscillation period against $2\pi\sqrt{m/k}$.
  5. *Friction on an Inclined Plane* — Determine the critical slip angle and verify $a = g(\sin	heta - \mu_k\cos	heta)$.
  - Every experiment lets you record multiple runs, write lab conclusions, and export a formatted **PDF Report**.
- **Law Demonstrations (`/experiments/laws`):** 10 interactive sandbox demonstrations pairing visual multi-body physics with live formula substitution and a side-by-side formula reference panel.
- **Analytics (`/analytics`):** Live multi-chart telemetry across Projectile, Pendulum, SHM, Inclined Plane, Collisions, and Sandbox simulations with `10 s` / `30 s` window toggles and **Export CSV**.
- **Physics Concepts (`/concepts`):** 37 searchable physics equations organized across *Kinematics*, *Dynamics*, *Momentum*, *Energy*, *Oscillations*, and *Rotational Motion* with physical explanations, variable tables, and dimensional formulas.

---

## Screenshots Gallery

| Multi-Body Sandbox (`/lab`) | Projectile Motion (`/lab/projectile`) |
| :---: | :---: |
| ![Sandbox Lab](docs/screenshots/02-sandbox-lab.png) | ![Projectile Motion](docs/screenshots/03-projectile-motion.png) |
| **Damped Oscillation (`/lab/dhm`)** | **Nonlinear RK4 Pendulum (`/lab/pendulum`)** |
| ![Damped Oscillation](docs/screenshots/04-damped-oscillation.png) | ![Nonlinear Pendulum](docs/screenshots/05-pendulum-rk4.png) |
| **Inclined Plane (`/lab/incline`)** | **Rotational Dynamics (`/lab/rotational`)** |
| ![Inclined Plane](docs/screenshots/06-inclined-plane.png) | ![Rotational Dynamics](docs/screenshots/07-rotational-dynamics.png) |
| **Guided Experiment & PDF Report (`/experiments`)** | **Newton's Law Demonstrations (`/experiments/laws`)** |
| ![Guided Experiment](docs/screenshots/08-guided-experiment.png) | ![Law Demonstrations](docs/screenshots/09-law-demonstrations.png) |
| **Real-Time Analytics & CSV Export (`/analytics`)** | **Physics Concepts Formula Library (`/concepts`)** |
| ![Analytics Telemetry](docs/screenshots/10-analytics-telemetry.png) | ![Physics Concepts](docs/screenshots/11-physics-concepts.png) |

---

## System Architecture

```text
┌───────────────────────────────────────────────────────────────┐
│  React 19 + TypeScript (Vite / TanStack Router)               │
│  Dashboard · Lab (9 Modules) · Concepts · Experiments · Data  │
│  Canvases render per-frame snapshots; panels update at 10 Hz  │
└───────────────────────────────┬───────────────────────────────┘
                                │  Commands in, JSON snapshots out
┌───────────────────────────────▼───────────────────────────────┐
│  WebAssembly Bridge (Emscripten + Embind)                     │
│  physics_engine.wasm / physics_engine.js                      │
│  WebAPI Facade: Sandbox bindings + SimulationManager bindings │
└───────────────────────────────┬───────────────────────────────┘
                                │
┌───────────────────────────────▼───────────────────────────────┐
│  C++17 Physics Engine (Zero Third-Party Dependencies)         │
│  Sandbox:  PhysicsEngine → World → PhysicsObject, Force,      │
│            CollisionManager                                   │
│  Labs:     Simulation (abstract) → Dedicated Sim Modules      │
│  Shared:   FreeBodyDiagram, SeriesRecorder, Environment       │
└───────────────────────────────────────────────────────────────┘
```

### C++ Engine Class Hierarchy

```mermaid
classDiagram
    class Simulation {
      <<abstract>>
      +initialize()*
      +update(dt)*
      +reset()*
      +stateJSON()*
      +seriesJSON(n)*
      +forces() vector~ForceVector~
      +advance(seconds)
      +setParameter(name, value)
    }
    Simulation <|-- ProjectileSimulation
    Simulation <|-- InclinedPlaneSimulation
    Simulation <|-- CollisionSimulation
    Simulation <|-- OscillatorSimulation
    OscillatorSimulation <|-- PendulumSimulation
    OscillatorSimulation <|-- SHMSimulation
    Simulation o-- SeriesRecorder
    ProjectileSimulation o-- Environment
    SimulationManager o-- Simulation
    SimulationFactory ..> Simulation : creates

    class Shape { <<abstract>> }
    Shape <|-- Circle
    Shape <|-- Rectangle
    Shape <|-- Triangle

    class PhysicsObject { <<abstract>> }
    PhysicsObject <|-- DynamicObject
    PhysicsObject <|-- StaticObject
    PhysicsObject o-- Shape

    class Force { <<abstract>> +forceOn(obj)* +apply(obj) }
    Force <|-- GravityForce
    Force <|-- FrictionForce
    Force <|-- AppliedForce

    World o-- PhysicsObject
    World o-- Force
    World o-- CollisionManager
```

### Frame Execution & Numerical Integration

1. **Deterministic Fixed Timestep:** `Simulation::advance(seconds)` accumulates elapsed frame time and steps the engine in fixed `1/240 s` increments (clamping frame deltas at `0.25 s` so inactive browser tabs never trigger catch-up bursts). The Sandbox uses an adjustable timestep defaulting to `0.05 s`.
2. **Problem-Specific Integrators:**
   - **Sandbox:** Semi-implicit Euler for responsive multi-body interaction.
   - **Projectile Motion:** Velocity Verlet with exact analytical landing-instant interpolation.
   - **Spring-Mass (SHM):** Symplectic Velocity Verlet with substeps to keep total mechanical energy bounded.
   - **Pendulum & Damped Oscillation:** 4th-order Runge-Kutta (`rk4Step<N>`) with substeps for nonlinear and velocity-damped dynamics.
   - **Inclined Plane:** Piecewise exact constant-acceleration kinematics split cleanly at static-to-kinetic stick/slip transitions.
   - **Collisions:** Exact free flight paired with analytic impulse resolution at the exact contact instant.

---

## Object-Oriented Design

Every OOP principle in the C++17 codebase serves a direct architectural role:

| OOP Concept | Implementation in `backend/` | Engineering Purpose |
| :--- | :--- | :--- |
| **Abstraction** | `Shape`, `PhysicsObject`, `Force`, `Simulation` (pure virtual interfaces) | `SimulationManager` and `World` execute any simulation or body polymorphically without concrete coupling. |
| **Inheritance** | `Circle/Rectangle/Triangle : Shape`; `DynamicObject/StaticObject : PhysicsObject`; `GravityForce/FrictionForce/AppliedForce : Force`; `Pendulum/SHM : OscillatorSimulation : Simulation` | Eliminates duplicated state and shares period-tracking logic across oscillators. |
| **Runtime Polymorphism** | `World` applies forces via `Force::forceOn()`; each lab overrides `Simulation::update()`; `SimulationFactory` returns `std::unique_ptr<Simulation>` | Single simulation loop drives heterogeneous physical models. |
| **Encapsulation** | Private state with validated setters (`setLaunchSpeed`, `setStaticFriction`), centralized `parameterSpecs()`, and custom `Exceptions.h` hierarchy | Prevents invalid physical states and preserves previous values on rejected inputs. |
| **Composition** | `PhysicsObject` owns a `Shape`; `World` owns objects, forces, and `CollisionManager`; simulations own `Environment` and `SeriesRecorder` | Clean ownership boundaries via smart pointers. |
| **Operator Overloading** | `Vector2D`: `+`, `-`, `*`, `/`, unary `-`, scalar multiplication, `+=`, `-=`, `*=`, `/=`, `==`, `!=`, `<<`, `>>`, `dot`, `cross`, `rotated` | Vector physics equations translate directly into readable C++. |
| **Templates** | `ObjectManager<T>`, `TimeSeries<T>` (bounded ring buffer), `rk4Step<N, Derivative>`, `clampValue<T>` | Type-safe generic containers and numerical solvers reused across modules. |
| **Design Patterns** | `SimulationFactory` (Factory), `WebAPI` (Facade), `Simulation::advance()` & `Force::apply()` (Template Method) | Single extension point for new modules and a narrow, stable JS/WASM boundary. |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Physics Engine** | C++17, Standard Template Library (STL), zero external C++ dependencies |
| **WebAssembly Bridge** | Emscripten (`emcc`), Embind (`physics_engine.wasm` + `physics_engine.js`) |
| **Frontend Framework** | React 19, TypeScript (strict mode), TanStack Start / Router, Vite |
| **UI & Styling** | Tailwind CSS 4, shadcn/ui (Radix Primitives), Lucide Icons, Inter |
| **Data Visualization** | Recharts (interactive telemetry), custom HTML5 Canvas renderers |
| **Report & Data Export** | `jsPDF` (lazy-loaded PDF lab reports), native CSV telemetry exporter |
| **Testing & QA** | Custom C++ assertion suite (`make test`), Playwright E2E suite (`e2e/`), ESLint + Prettier |

---

## Installation & Local Setup

### Prerequisites
- **Node.js** `20.19+` (or `22.12+`) and **npm**
- **g++** with C++17 support *(optional, for running native C++ unit tests)*
- **[Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html)** (`emcc`) *(optional — precompiled `physics_engine.js` and `physics_engine.wasm` are already bundled in `frontend/public/`)*

### 1. Clone and Run the Web Application
```bash
git clone https://github.com/rohansolanke007/KINETIQ.git
cd KINETIQ/frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

### 2. Build & Test the C++ Engine
```bash
cd backend
make          # Compiles native console binary -> bin/physics_engine
make test     # Executes 14,916 C++ unit & analytical verification checks
make run      # Runs the native console application
make web      # Recompiles C++ to WebAssembly via build_web.sh -> ../frontend/public
```

### 3. Production Build & Static Checks
```bash
cd frontend
npm run build        # Production bundle
npx tsc --noEmit     # Strict TypeScript check
npm run lint         # ESLint + Prettier verification
```

---

## Testing & Verification

- **C++ Unit & Physics Verification (`backend/tests/test_main.cpp`):** Runs **14,916 automated checks** verifying projectile $T, H, R$ across 420 parameter combinations, SHM period and energy conservation, nonlinear pendulum periods against exact elliptic integrals from $5^\circ$ to $170^\circ$, incline stick/slip critical angles, elastic/inelastic collision momentum and $\Delta KE$ across mass ratios, free-body diagram force sums ($\Sigma ec{F} = mec{a}$), and input validation exceptions.
- **End-to-End Browser Suite (`e2e/smoke_test.py`):** Runs **43 Playwright checks** verifying zero console errors across all routes, numerical UI readouts, CSV headers, and generated PDF text:
  ```bash
  pip install playwright && playwright install chromium
  cd frontend && npm run dev        # Terminal 1
  python3 e2e/smoke_test.py         # Terminal 2
  ```

---

## Project Structure

```text
KINETIQ/
├── backend/                     # C++17 physics engine
│   ├── include/                 # Abstract bases, simulation headers, Vector2D, Exceptions
│   ├── src/                     # Engine implementations & Embind WebAPI facade
│   ├── tests/test_main.cpp      # 14,916 C++ unit & analytical checks
│   ├── build_web.sh             # Emscripten WebAssembly build script
│   └── Makefile                 # Native & WebAssembly build targets
├── frontend/                    # React 19 + TypeScript application
│   ├── public/                  # Precompiled physics_engine.wasm & physics_engine.js
│   └── src/
│       ├── routes/              # Dashboard, Lab modules, Concepts, Experiments, Analytics, About
│       ├── components/          # Physics canvases, FBD renderers, Recharts panels, shadcn/ui
│       ├── lib/physics/         # WebAssembly bridge, React hooks, sandbox preset scenes
│       └── lib/experiments/     # Guided experiment definitions, observations & jsPDF generator
├── e2e/                         # Playwright smoke tests & automated screenshot capture
└── docs/                        # WebAssembly API reference (WASM_API.md) & screenshots
```

---

## Known Limitations & Future Scope

### Known Limitations
- **Sandbox Collision Geometry:** Polygon shapes (rectangles and triangles) in the multi-body Sandbox use bounding-circle collision detection; dedicated collision physics uses exact 1D disc impulse resolution.
- **Sandbox Friction & Integrator:** The multi-body Sandbox retains its original $\mu m \cdot 9.8$ friction law and semi-implicit Euler integrator (`dt = 0.05 s`) for backward compatibility with existing scenes, whereas dedicated lab modules use full variable-$g$ Coulomb friction and higher-order integrators.
- **Client-Side Persistence:** Recorded experiment observations, notes, and learning progress are stored in browser `localStorage`.

### Future Scope
- Separating Axis Theorem (SAT) polygon collisions, rotational torque, and spring/pendulum constraints inside the multi-body Sandbox.
- 2D oblique collision module and damped-oscillator guided experiment.
- Air drag modeling and orbital mechanics simulations.
- Cloud/file export for custom sandbox scenes and shareable experiment URLs.

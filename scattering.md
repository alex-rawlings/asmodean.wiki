# Scattering experiments

Run scattering experiments: settings, the time limit, and integration.

[`integrate()`](#integrate) integrates one `BodySystem` in an
`ExternalPotential` (optionally with
`DynamicalFriction`) and returns a
`ScatteringResult`. [`integrate_ensemble()`](#integrate_ensemble) integrates many
independent experiments in parallel (OpenMP in the C++ core).
[`ScatteringSetup`](#class-scatteringsetup) bundles everything one experiment needs, and saves to
/ loads from a `.npz` file (see `scripts/make_system.py` and
`scripts/run_scattering.py`).

The integration stops at the first of (see [`IntegrationSettings`](#class-integrationsettings)):

* the time limit, `n_periods` reference periods;
* every body merged into one (pairs closer than `collision_distance` are
  lumped together);
* at most one body left after an ejection (a body beyond `ejection_radius`
  that has escaped is removed and no longer integrated);
* optionally, a pair of bodies (a massive black hole binary) becoming hard
  (see `hard_binary_dispersion`);
* the step limit, or an integration error.


### *class* IntegrationSettings

`IntegrationSettings(n_periods=100.0, period='internal', n_samples=2000, collision_distance=None, ejection_radius=None, ejection_reference='system', rel_tol=1e-11, abs_tol=1e-14, step_factor=0.1, kernel_step_factor=0.01, max_steps=100000000, stepper='rkf78', record_trajectory=True, hard_binary_dispersion=None)`

How to integrate a scattering experiment (physical units).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_periods** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Time limit, in reference periods (see `period`). |
| **period** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The reference period: a physical time, or how to estimate it from the initial conditions (see [`estimate_period()`](#estimate_period)): `"internal"` (default) – the Keplerian period `2 pi sqrt(R^3 / (G M))` of the bodies’ total mass `M` at their mass-weighted RMS radius `R` about their centre of mass; `"binary"` – the Keplerian period of the most tightly bound pair; `"circular"` – the circular period of the external potential at the bodies’ mass-weighted mean distance from its centre. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of uniformly spaced output samples over the full time limit (fewer are recorded if the integration stops early; the final state is always recorded). |
| **collision_distance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Two bodies closer than this are merged (momentum-conserving). None disables mergers. |
| **ejection_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Bodies beyond this distance that have escaped are removed. None disables ejections. |
| **ejection_reference** | *{"system"* *,*  *"centre"}* *,* *optional* | `"system"` (default): distance and escape are measured relative to the centre of mass of the other bodies, which the body must be unbound from (and not bound to any single one of them). `"centre"`: relative to the potential centre, with positive energy in the potential plus the other bodies’ field. |
| **rel_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative error tolerance of the adaptive integrator. |
| **abs_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Absolute error tolerance, in the potential’s internal units. |
| **step_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Caps each step at this fraction of the shortest pairwise crossing or free-fall time, so encounters and collisions are never stepped over. |
| **kernel_step_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | While two bodies are inside (1.2 times) their softening kernel, caps each step so they move at most this fraction of the kernel length `h = 2.8 epsilon` relative to each other. The spline force is only piecewise smooth, which fools the error estimate of a high-order integrator; without this cap a passage through the kernel can lose energy far beyond the tolerance. |
| **max_steps** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Stop after this many accepted steps. |
| **stepper** | *{"rkf78"* *,*  *"dopri5"}* *,* *optional* | Runge-Kutta-Fehlberg 7(8) (default) or Dormand-Prince 5(4). |
| **record_trajectory** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Record the `n_samples` samples (default); if False only the initial and final states are kept (e.g. for large ensembles). |
| **hard_binary_dispersion** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or*  *"friction"* *,* *optional* | Stop once a pair of bodies – assumed to be a massive black hole binary – becomes hard: bound, with semimajor axis `a <= a_h = G mu / (4 sigma^2)`, where `mu` is the pair’s reduced mass and `sigma` the background 1D velocity dispersion (Merritt 2013, ch. 8). A float is a fixed `sigma` (physical velocity); `"friction"` takes `sigma` from the dynamical-friction profile at the pair’s centre-of-mass distance from the potential centre (needs dynamical friction). None (default) disables the criterion. It is tested after every step, and at the start: a binary that is already hard stops the integration at once. The stop is recorded as a `"hard_binary"` event, with the pair’s semimajor axis and eccentricity. |



#### to_core

`to_core(units, t_max)`

The C++ settings, in internal units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | The internal unit system. |
| **t_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time limit (physical time). |

* **Returns:**
  **settings** – The C++ settings object.
* **Return type:**
  asmodean._core.IntegrationSettings


#### to_arrays

`to_arrays(prefix='settings/')`

Serialise to a dict of NumPy arrays (`None` stored as `"None"`).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix for every key. |

* **Returns:**
  **arrays** – The settings.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict) of str to numpy.ndarray


#### *classmethod* from_arrays

`from_arrays(arrays, prefix='settings/')`

Rebuild from [`to_arrays()`](#to_arrays) output.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **arrays** | *mapping* *of* *str to numpy.ndarray* | The stored arrays. |
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix used when storing. |

* **Returns:**
  **settings** – The settings.
* **Return type:**
  [IntegrationSettings](#class-integrationsettings)


### estimate_period

`estimate_period(system, potential=None, method='internal')`

The reference period that sets the time limit.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **system** | [*BodySystem*](bodies.md#class-bodysystem) | The initial bodies. |
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) *,* *optional* | The background potential (needed for `"circular"`). |
| **method** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | A physical time (returned as is), or `"internal"`, `"binary"` or `"circular"` (see [`IntegrationSettings`](#class-integrationsettings)). |

* **Returns:**
  **period** – The period (physical time).
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the period cannot be estimated with the chosen method.


### integrate

`integrate(system, potential=None, settings=None, friction=None, **overrides)`

Integrate one scattering experiment.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **system** | [*BodySystem*](bodies.md#class-bodysystem) | The initial bodies (at most 10). |
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) *,* *optional* | The static background potential; none by default. |
| **settings** | [*IntegrationSettings*](#class-integrationsettings) *,* *optional* | Integration settings; defaults if omitted. |
| **friction** | [*DynamicalFriction*](friction.md#class-dynamicalfriction) *,* *optional* | Dynamical friction; off if omitted. |
| **\*\*overrides** |  | Individual [`IntegrationSettings`](#class-integrationsettings) fields overriding `settings`. |

* **Returns:**
  **result** – Trajectories, events and final states, in physical units.
* **Return type:**
  [ScatteringResult](results.md#class-scatteringresult)


### integrate_ensemble

`integrate_ensemble(systems, potential=None, settings=None, friction=None, progress=False, **overrides)`

Integrate many independent experiments in parallel (OpenMP).

Every system must have the same number of bodies. With no potential the
internal units are matched to the first system. Set
`record_trajectory=False` to keep only initial and final states when the
ensemble is large.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **systems** | *sequence* *of* [*BodySystem*](bodies.md#class-bodysystem) | The initial conditions of each experiment. |
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) *,* *optional* | The shared background potential. |
| **settings** | [*IntegrationSettings*](#class-integrationsettings) *,* *optional* | Shared integration settings (the period is estimated per system). |
| **friction** | [*DynamicalFriction*](friction.md#class-dynamicalfriction) *,* *optional* | Shared dynamical friction. |
| **progress** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Print progress every 10% of experiments. |
| **\*\*overrides** |  | Individual [`IntegrationSettings`](#class-integrationsettings) fields overriding `settings`. |

* **Returns:**
  **results** – One result per system, in order; None for an experiment whose
  integration raised (e.g. invalid initial conditions).
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [ScatteringResult](results.md#class-scatteringresult) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the systems differ in their number of bodies.


### *class* ScatteringSetup

`ScatteringSetup(system, potential=None, friction=None, settings=None)`

Everything one experiment needs, savable to a `.npz` file.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **system** | [*BodySystem*](bodies.md#class-bodysystem) | The initial bodies. |
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) *,* *optional* | The background potential (None: no potential). |
| **friction** | [*DynamicalFriction*](friction.md#class-dynamicalfriction) *,* *optional* | Dynamical friction (None: off). |
| **settings** | [*IntegrationSettings*](#class-integrationsettings) *,* *optional* | Integration settings. |



#### run

`run(**overrides)`

Integrate this experiment.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*overrides** |  | Individual [`IntegrationSettings`](#class-integrationsettings) fields to override. |

* **Returns:**
  **result** – The result.
* **Return type:**
  [ScatteringResult](results.md#class-scatteringresult)


#### save

`save(path)`

Write the setup to a `.npz` archive.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | Destination (`.npz` is appended by NumPy if absent). |

* **Returns:**
  **path** – The path written.
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### *classmethod* load

`load(path)`

Read a setup written by [`save()`](#save).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | A `.npz` file written by [`save()`](#save). |

* **Returns:**
  **setup** – The setup.
* **Return type:**
  [ScatteringSetup](#class-scatteringsetup)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file is not a asmodean setup.

# Analysis

Analysis of scattering results: bound pairs, orbital elements, outcomes.

The two-body quantities here are Keplerian (unsoftened, and ignoring the
external potential and the other bodies), which is the standard description of
a binary that is compact compared to its surroundings.

[`classify_outcome()`](#classify_outcome) labels an experiment by comparing the most tightly
bound pair at the start with the one at the end, in the language of
binary-single scattering:

* `"merger"` – at least one merger happened;
* `"flyby"` – the same pair is the most bound one at the end (the binary
  survived, perhaps hardened or softened);
* `"exchange"` – a different pair is the most bound one at the end;
* `"ionisation"` – no pair is bound at the end;
* `"unbound"` – no pair was bound at the start.

[`hard_binary_semimajor_axis()`](#hard_binary_semimajor_axis) gives the semimajor axis `a_h` below
which a massive black hole binary is hard (the criterion behind
`IntegrationSettings.hard_binary_dispersion`).

`Outcome.resolved` records whether the interaction was over when the
integration stopped (an ejection or merger ended it) or merely ran out of time.


### *class* OrbitalElements

`OrbitalElements(semimajor_axis, eccentricity, energy, period, pericentre, apocentre, inclination, separation, bound)`

Keplerian elements of a two-body orbit.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | `a = -G M / (2 E)`; negative for an unbound (hyperbolic) orbit. |
| **eccentricity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Eccentricity. |
| **energy** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Specific orbital energy `v^2 / 2 - G M / r`. |
| **period** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Orbital period (infinite if unbound). |
| **pericentre** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Pericentre distance `a (1 - e)` (`\|a\| (e - 1)` if unbound). |
| **apocentre** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Apocentre distance `a (1 + e)` (infinite if unbound). |
| **inclination** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Inclination of the orbital plane to the x-y plane (radians). |
| **separation** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Current separation. |
| **bound** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) | Whether the orbit is bound (`energy < 0`). |



### orbital_elements

`orbital_elements(m_1, m_2, x_1, x_2, v_1, v_2, G)`

Keplerian elements of the relative orbit of two bodies.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **m_1** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Masses. |
| **m_2** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Masses. |
| **x_1** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) positions. |
| **x_2** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) positions. |
| **v_1** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) velocities. |
| **v_2** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) velocities. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Gravitational constant. |

* **Returns:**
  **elements** – The elements of the relative orbit.
* **Return type:**
  [OrbitalElements](#class-orbitalelements)


### *class* BoundPair

`BoundPair(body_1, body_2, elements, binding_energy)`

A gravitationally bound pair of bodies.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **body_1** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | The bodies’ indices (`body_1 < body_2`). |
| **body_2** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | The bodies’ indices (`body_1 < body_2`). |
| **elements** | [*OrbitalElements*](#class-orbitalelements) | The pair’s relative orbit. |
| **binding_energy** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | `-E_orb` of the pair: `G m_1 m_2 / (2 a)` (positive). |



#### *property* bodies *: [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[[int](https://docs.python.org/3/builtins/functions.html#int), [int](https://docs.python.org/3/builtins/functions.html#int)]*

The two body indices.

* **Returns:**
  **bodies** – `(body_1, body_2)`.
* **Return type:**
  [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple) of [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* semimajor_axis *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Semimajor axis of the pair.

* **Returns:**
  **a** – The semimajor axis.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### *property* eccentricity *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Eccentricity of the pair.

* **Returns:**
  **e** – The eccentricity.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### *property* period *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Orbital period of the pair.

* **Returns:**
  **period** – The period.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


### bound_pairs_from_state

`bound_pairs_from_state(masses, positions, velocities, G)`

Every bound pair among a set of bodies, most tightly bound first.

Bodies with non-finite mass (inactive in a result) are skipped.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **masses** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n,) masses. |
| **positions** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n, 3) positions. |
| **velocities** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n, 3) velocities. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Gravitational constant. |

* **Returns:**
  **pairs** – Bound pairs sorted by decreasing binding energy `G m_1 m_2 / (2a)`.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [BoundPair](#class-boundpair)


### bound_pairs

`bound_pairs(result, sample=-1)`

Bound pairs of the active bodies at one sample of a result.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **result** | [*ScatteringResult*](results.md#class-scatteringresult) | The result. |
| **sample** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Sample index (default the final state). |

* **Returns:**
  **pairs** – Bound pairs, most tightly bound first.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [BoundPair](#class-boundpair)


### pair_elements

`pair_elements(result, body_1, body_2)`

Orbital elements of one pair at every sample.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **result** | [*ScatteringResult*](results.md#class-scatteringresult) | The result. |
| **body_1** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The bodies (index or label). |
| **body_2** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The bodies (index or label). |

* **Returns:**
  **elements** – One entry per sample; None where either body is inactive.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [OrbitalElements](#class-orbitalelements) or None


### hard_binary_semimajor_axis

`hard_binary_semimajor_axis(mass_1, mass_2, dispersion, G)`

Semimajor axis below which a massive black hole binary is hard.

`a_h = G mu / (4 sigma^2)`, with `mu = m_1 m_2 / (m_1 + m_2)` the
reduced mass and `sigma` the 1D velocity dispersion of the surrounding
stars (Merritt 2013, *Dynamics and Evolution of Galactic Nuclei*,
ch. 8).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass_1** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | The binary’s masses. |
| **mass_2** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | The binary’s masses. |
| **dispersion** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | Background 1D velocity dispersion. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Gravitational constant. |

* **Returns:**
  **a_h** – The hard-binary semimajor axis.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float) or [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


### *class* Outcome

`Outcome(kind, resolved, stop_reason, initial_pair, final_pair, ejected, mergers)`

Classification of a scattering experiment.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **kind** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | `"merger"`, `"flyby"`, `"exchange"`, `"ionisation"` or `"unbound"` (see the module docstring). |
| **resolved** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) | Whether the interaction had ended when the integration stopped (every body merged, or only non-interacting bodies remain after an ejection). |
| **stop_reason** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Why the integration stopped. |
| **initial_pair** | [*BoundPair*](#class-boundpair) *or* *None* | The most tightly bound pair at the start. |
| **final_pair** | [*BoundPair*](#class-boundpair) *or* *None* | The most tightly bound pair at the end. |
| **ejected** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*int*](https://docs.python.org/3/builtins/functions.html#int) | Ejected bodies. |
| **mergers** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) | `(survivor, absorbed)` of each merger. |



#### describe

`describe(labels=None)`

One-paragraph description.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **labels** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Body names (default indices). |

* **Returns:**
  **text** – The description.
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


### classify_outcome

`classify_outcome(result)`

Classify a scattering experiment (see the module docstring).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **result** | [*ScatteringResult*](results.md#class-scatteringresult) | The result. |

* **Returns:**
  **outcome** – The classification.
* **Return type:**
  [Outcome](#class-outcome)

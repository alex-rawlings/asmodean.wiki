# Results

The outcome of one scattering experiment: trajectories, events, energies.

A [`ScatteringResult`](#class-scatteringresult) holds, in physical units, the uniformly sampled
trajectory of every body (NaN once a body has merged away or been ejected), the
list of [`Event`](#class-event) s (mergers, ejections and the hard-binary stop), each
body’s final state, the
energy bookkeeping and why the integration stopped. It saves to and loads from
a `.npz` archive, and draws the basic diagnostic plots.

Energy bookkeeping: `ScatteringResult.energy` is the total energy of the
bodies still active (kinetic + external potential + softened pairwise),
`energy_removed` the cumulative energy carried off by
mergers and ejections, and `friction_work` the
cumulative work done by dynamical friction (negative). `energy +
energy_removed - friction_work` is conserved to integration accuracy; see
[`ScatteringResult.energy_error()`](#energy_error).


### *class* Event

`Event(time, kind, body, partner, mass, position, velocity, value, eccentricity=None)`

A merger, an ejection, or a binary becoming hard.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **time** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | When it happened (physical time). |
| **kind** | *{"merger"* *,*  *"ejection"* *,*  *"hard_binary"}* | The event type. |
| **body** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Merger: the surviving body (the more massive of the pair), which now carries the combined mass. Ejection: the ejected body. Hard binary: the more massive member of the pair. |
| **partner** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* *None* | Merger: the body absorbed into `body`. Ejection: None. Hard binary: the other member of the pair. |
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Mass of `body` after the event (hard binary: the pair’s total mass). |
| **position** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) position of `body` just after the event (for a merger or a hard binary, the pair’s centre of mass). |
| **velocity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) velocity of `body` just after the event (likewise). |
| **value** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Merger: relative speed of the pair at contact (physical velocity). Ejection: the escape energy per unit mass that qualified it (positive; physical velocity^2), relative to the rest of the bodies or to the potential centre depending on the ejection reference. Hard binary: the pair’s semimajor axis (physical length). |
| **eccentricity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | Hard binary: the pair’s (Keplerian) eccentricity when it became hard. None for other events. |



### *class* ScatteringResult

`ScatteringResult(labels, times, positions, velocities, masses, energy, energy_removed, friction_work, events, status, merged_into, final_time, final_masses, final_positions, final_velocities, stop_reason, t_end, n_steps, n_failed_steps, period, n_periods, units, metadata=<factory>)`

Trajectories and outcome of one scattering experiment (physical units).

Not usually constructed directly; returned by `asmodean.integrate()` and
[`load()`](#classmethod-load).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **labels** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Body names. |
| **times** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out,) sample times. |
| **positions** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out, n, 3) positions (NaN for inactive bodies). |
| **velocities** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out, n, 3) velocities (NaN for inactive bodies). |
| **masses** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out, n) masses (NaN for inactive bodies; a merger survivor’s grows). |
| **energy** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out,) total energy of the active bodies. |
| **energy_removed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out,) cumulative energy carried off by mergers and ejections. |
| **friction_work** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_out,) cumulative work done by dynamical friction. |
| **events** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*Event*](#class-event) | Mergers, ejections and the hard-binary stop, in time order. |
| **status** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Final status of each body: `"active"`, `"merged"` or `"ejected"`. |
| **merged_into** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n,) index of the body each merged body was absorbed into (-1 otherwise). |
| **final_time** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n,) time of each body’s final state (`t_end` if still active). |
| **final_masses** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n,) mass of each body in its final state. |
| **final_positions** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n, 3) position of each body in its final state (for a merged body, at contact; for an ejected one, at ejection). |
| **final_velocities** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n, 3) velocity of each body in its final state. |
| **stop_reason** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Why the integration stopped (one of `STOP_REASONS`). |
| **t_end** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time the integration stopped. |
| **n_steps** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Accepted integration steps. |
| **n_failed_steps** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Rejected (retried) integration steps. |
| **period** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | The reference period the time limit was set from. |
| **n_periods** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | The time limit in units of `period`. |
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | The internal unit system the core integrated in. |
| **metadata** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Provenance (integration settings, potential and friction options). |



#### *classmethod* from_core

`from_core(raw, labels, units, period, n_periods, metadata=None)`

Convert the C++ core’s result dict to physical units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **raw** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Output of `asmodean._core.integrate`. |
| **labels** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Body names. |
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | The internal unit system of the integration. |
| **period** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Reference period (physical time). |
| **n_periods** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time limit in units of `period`. |
| **metadata** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Provenance to attach. |

* **Returns:**
  **result** – The result in physical units.
* **Return type:**
  [ScatteringResult](#class-scatteringresult)


#### *property* n_bodies *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of bodies at the start.

* **Returns:**
  **n** – The initial body count.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* n_samples *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of recorded samples.

* **Returns:**
  **n** – Length of `times`.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* active *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Which bodies are active at each sample.

* **Returns:**
  **active** – (n_out, n) boolean mask.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* mergers *: [List](https://docs.python.org/3/library/typing.html#typing.List)[[Event](#class-event)]*

The merger events.

* **Returns:**
  **events** – Mergers, in time order.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [Event](#class-event)


#### *property* ejections *: [List](https://docs.python.org/3/library/typing.html#typing.List)[[Event](#class-event)]*

The ejection events.

* **Returns:**
  **events** – Ejections, in time order.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [Event](#class-event)


#### *property* hard_binary *: [Event](#class-event) | [None](https://docs.python.org/3/builtins/constants.html#None)*

The event that stopped the integration on a binary becoming hard.

* **Returns:**
  **event** – The `"hard_binary"` event (`body` and `partner` are the pair,
  `value` its semimajor axis and `eccentricity` its
  eccentricity), or None if no binary became hard.
* **Return type:**
  [Event](#class-event) or None


#### *property* remaining *: [List](https://docs.python.org/3/library/typing.html#typing.List)[[int](https://docs.python.org/3/builtins/functions.html#int)]*

Indices of the bodies still active at the end.

* **Returns:**
  **indices** – The surviving bodies.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [int](https://docs.python.org/3/builtins/functions.html#int)


#### index

`index(body)`

Index of a body given by index or label.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **body** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Index or label. |

* **Returns:**
  **index** – The body index.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### separation

`separation(body_1, body_2)`

Distance between two bodies at every sample.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **body_1** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The bodies (index or label). |
| **body_2** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The bodies (index or label). |

* **Returns:**
  **separation** – (n_out,) distance; NaN where either is inactive.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### centre_of_mass

Centre of mass of the active bodies at every sample.

* **Returns:**
  * **position** (*numpy.ndarray*) – (n_out, 3) centre-of-mass position.
  * **velocity** (*numpy.ndarray*) – (n_out, 3) centre-of-mass velocity.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### energy_error

Relative error of the conserved energy budget.

* **Returns:**
  **error** – (n_out,) `(E + E_removed - W_df - E_0) / |E_0|`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

### Notes

The error is relative to the initial total energy. Close encounters
reach kinetic energies far above `|E_0|`, so a given relative
accuracy per step shows up amplified by `KE_peri / |E_0|` here.


#### summary

Human-readable summary of the outcome.

* **Returns:**
  **text** – Multi-line description.
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### save

`save(path)`

Write the result to a `.npz` archive.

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

Read a result written by [`save()`](#save).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | A `.npz` file written by [`save()`](#save). |

* **Returns:**
  **result** – The reconstructed result.
* **Return type:**
  [ScatteringResult](#class-scatteringresult)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file is not a asmodean result.


#### plot_trajectories

`plot_trajectories(plane='xy', frame='inertial', ax=None, mark_events=True, colour_by_time=True, cmap='cividis')`

Projected trajectories of every body, optionally coloured by time.

With `colour_by_time` (default) each trajectory is drawn as a line
whose colour follows the sample time, on one colour scale shared by
every body and every panel (from the first to the last sample, shown
by a single colourbar); the bodies are then told apart by the shape of
the marker at their starting point. Otherwise each body gets its own
solid colour.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **plane** | *{"xy"* *,*  *"xz"* *,*  *"yz"* *,*  *"all"}* *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Projection plane(s): one plane, several (one panel each), or `"all"` for x-y, x-z and y-z side by side. |
| **frame** | *{"inertial"* *,*  *"centre_of_mass"}* *,* *optional* | Plot positions as integrated (relative to the potential centre), or relative to the instantaneous centre of mass of the active bodies. |
| **ax** | *matplotlib.axes.Axes* *or* *sequence* *of* *Axes* *,* *optional* | Axes to draw into, one per plane; a new figure is created if omitted. |
| **mark_events** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Mark mergers (star) and ejections (cross). |
| **colour_by_time** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Colour the lines by time (default) rather than by body. |
| **cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Colormap for the time colouring. |

* **Returns:**
  **ax** – The axes drawn on: a single Axes when one plane was requested
  as a string, otherwise an array with one Axes per plane.
* **Return type:**
  matplotlib.axes.Axes or [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If a plane, `frame` or the number of axes is not recognised.


#### plot_separations

`plot_separations(pairs=None, ax=None)`

Pairwise separations against time.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pairs** | *sequence* *of* [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *,* *optional* | `(body_1, body_2)` pairs (index or label); default every pair. |
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into; a new figure is created if omitted. |

* **Returns:**
  **ax** – The axes drawn on.
* **Return type:**
  matplotlib.axes.Axes


#### plot_energy

`plot_energy(ax=None)`

Energy-budget error against time (the integration-accuracy check).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into; a new figure is created if omitted. |

* **Returns:**
  **ax** – The axes drawn on.
* **Return type:**
  matplotlib.axes.Axes

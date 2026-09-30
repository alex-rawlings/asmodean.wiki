# Bodies

The bodies of a scattering experiment: masses, phase-space states, softening.

A [`BodySystem`](#class-bodysystem) holds at most `MAX_BODIES` (10) point masses in
physical units, each with its own mass and Gadget softening length, and
provides helpers for the usual scattering set-ups: a Keplerian binary from its
orbital elements ([`BodySystem.add_binary()`](#add_binary)), a body arriving on a
hyperbolic orbit with a given speed at infinity and impact parameter
([`BodySystem.add_incoming_body()`](#add_incoming_body)), or the black holes of a lanfear
snapshot ([`BodySystem.from_particles()`](#classmethod-from_particles)).

The orbital helpers are Keplerian: they ignore the external potential and any
bodies outside the pair/target, which is appropriate when the set-up is
compact compared to the scale on which the background varies.

Softening follows Gadget: each body’s `softening` is the Plummer-equivalent
length epsilon, and the force uses the cubic-spline kernel with compact
support `h = 2.8 epsilon` (Newtonian beyond `h`); two bodies interact with
the larger of their two kernel lengths. A softening of zero is exactly
Newtonian.


### rotation_matrix

`rotation_matrix(inclination, node, argument)`

Perifocal-to-reference rotation `Rz(node) Rx(inclination) Rz(argument)`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **inclination** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Inclination (radians). |
| **node** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Longitude of the ascending node (radians). |
| **argument** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Argument of pericentre (radians). |

* **Returns:**
  **rotation** – (3, 3) rotation matrix.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


### kepler_to_cartesian

`kepler_to_cartesian(mu, semimajor_axis, eccentricity, inclination=0.0, longitude_of_ascending_node=0.0, argument_of_pericentre=0.0, true_anomaly=0.0)`

Relative position and velocity of a bound Keplerian orbit.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mu** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | `G (m_1 + m_2)` in physical units. |
| **semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Semimajor axis (physical length). |
| **eccentricity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Eccentricity, `0 <= e < 1`. |
| **inclination** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians) relative to the x-y plane and x axis. |
| **longitude_of_ascending_node** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians) relative to the x-y plane and x axis. |
| **argument_of_pericentre** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians) relative to the x-y plane and x axis. |
| **true_anomaly** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbital phase (radians); zero is pericentre. |

* **Returns:**
  * **position** (*numpy.ndarray*) – (3,) separation vector `x_2 - x_1`.
  * **velocity** (*numpy.ndarray*) – (3,) relative velocity `v_2 - v_1`.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the elements do not describe a bound orbit.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


### *class* BodySystem

`BodySystem(G=43009.1)`

The bodies of one scattering experiment, in physical units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget: kpc, 1e10 Msun, km/s). Used by the orbital helpers; it must match the external potential’s. |



#### *classmethod* from_arrays

`from_arrays(masses, positions, velocities, softening=0.0, labels=None, G=43009.1)`

Build from arrays of masses and phase-space coordinates.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **masses** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n,) masses. |
| **positions** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n, 3) positions. |
| **velocities** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (n, 3) velocities. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Plummer-equivalent softening per body (or one value for all). |
| **labels** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Body names; default `body0`, `body1`, … |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system. |

* **Returns:**
  **system** – The bodies.
* **Return type:**
  [BodySystem](#class-bodysystem)


#### *classmethod* from_particles

`from_particles(particles, softening=0.0, labels=None, G=43009.1)`

Use particles of a lanfear snapshot (typically its black holes) as bodies.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | *lanfear.ParticleSystem* | The particles to turn into bodies, e.g. `ps.black_holes` of a prepared system (so they share the potential’s frame). |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Plummer-equivalent softening per body. |
| **labels** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Body names; default `"<species><particle ID>"`. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system. |

* **Returns:**
  **system** – The bodies.
* **Return type:**
  [BodySystem](#class-bodysystem)


#### add_body

`add_body(mass, position, velocity, softening=0.0, label=None)`

Add one body.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Mass (physical units). |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) position. |
| **velocity** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) velocity. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Plummer-equivalent softening length (zero: Newtonian). |
| **label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name; default `body<index>`. |

* **Returns:**
  **index** – The new body’s index.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the system is full, or the inputs are invalid.


#### add_binary

`add_binary(masses, semimajor_axis, eccentricity=0.0, inclination=0.0, longitude_of_ascending_node=0.0, argument_of_pericentre=0.0, true_anomaly=0.0, centre_position=(0.0, 0.0, 0.0), centre_velocity=(0.0, 0.0, 0.0), softening=0.0, labels=None)`

Add a Keplerian binary from its orbital elements.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **masses** | *sequence* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | `(m_1, m_2)`. |
| **semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Semimajor axis of the relative orbit. |
| **eccentricity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Eccentricity (`0 <= e < 1`). |
| **inclination** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians). |
| **longitude_of_ascending_node** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians). |
| **argument_of_pericentre** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orientation angles (radians). |
| **true_anomaly** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbital phase (radians); zero is pericentre. |
| **centre_position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) centre-of-mass position and velocity of the pair. |
| **centre_velocity** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) centre-of-mass position and velocity of the pair. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *sequence* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Plummer-equivalent softening of each member (or one for both). |
| **labels** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The two members’ names. |

* **Returns:**
  **indices** – The two new bodies’ indices.
* **Return type:**
  [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple) of [int](https://docs.python.org/3/builtins/functions.html#int)


#### add_incoming_body

`add_incoming_body(mass, v_infinity, impact_parameter, distance, target=None, rotation=None, softening=0.0, label=None)`

Add a body approaching a group of bodies on a hyperbolic orbit.

The target group is treated as a point mass at its centre of mass. The
new body is placed at `distance` from it on the incoming branch of the
hyperbola with speed at infinity `v_infinity` and impact parameter
`impact_parameter`, then the target is recoiled so that the combined
centre of mass and momentum of target + newcomer equal the target’s
original ones.

Before `rotation` is applied, the body starts on the negative x axis
relative to the target, moving in +x, with the orbit in the x-y plane
(angular momentum along -z).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Mass of the incoming body. |
| **v_infinity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Relative speed at infinity (> 0). |
| **impact_parameter** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Impact parameter (>= 0) of the relative orbit. |
| **distance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Initial separation from the target’s centre of mass; should be large compared to the target’s size. |
| **target** | *sequence* *of* [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Indices or labels of the target bodies; default every existing body. |
| **rotation** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3, 3) rotation matrix orienting the encounter (e.g. from `scipy.spatial.transform.Rotation.random().as_matrix()`). |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Plummer-equivalent softening of the new body. |
| **label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The new body’s name. |

* **Returns:**
  **index** – The new body’s index.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If there is no target or the geometry is impossible
      (`distance` inside the orbit’s reach for this impact parameter).


#### *property* n_bodies *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of bodies.

* **Returns:**
  **n** – The body count.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* masses *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Masses, (n,).

* **Returns:**
  **masses** – A copy of the masses.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* positions *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Positions, (n, 3).

* **Returns:**
  **positions** – A copy of the positions.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* velocities *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Velocities, (n, 3).

* **Returns:**
  **velocities** – A copy of the velocities.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* softening *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Plummer-equivalent softening lengths, (n,).

* **Returns:**
  **softening** – A copy of the softening lengths.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* labels *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)*

Body names.

* **Returns:**
  **labels** – A copy of the labels.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list) of [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### *property* total_mass *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Total mass of the bodies.

* **Returns:**
  **mass** – Sum of the masses.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### index

`index(label)`

Index of the body called `label`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | A body name. |

* **Returns:**
  **index** – Its index.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### centre_of_mass

`centre_of_mass(bodies=None)`

Centre-of-mass position and velocity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **bodies** | *sequence* *of* [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Subset of bodies (default all). |

* **Returns:**
  * **position** (*numpy.ndarray*) – (3,) centre-of-mass position.
  * **velocity** (*numpy.ndarray*) – (3,) centre-of-mass velocity.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### shift

`shift(position=(0.0, 0.0, 0.0), velocity=(0.0, 0.0, 0.0))`

Translate every body in position and velocity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) offset added to every position. |
| **velocity** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) offset added to every velocity. |

* **Return type:**
  None


#### rms_radius

Mass-weighted RMS distance of the bodies from their centre of mass.

* **Returns:**
  **radius** – `sqrt(sum m |x - X|^2 / M)`.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### energy

`energy(potential=None)`

Total energy: kinetic + external potential + softened pairwise.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) *,* *optional* | Background potential (default none). |

* **Returns:**
  **energy** – Total energy in physical units (mass velocity^2).
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### copy

An independent copy.

* **Returns:**
  **system** – The copy.
* **Return type:**
  [BodySystem](#class-bodysystem)


#### to_internal

`to_internal(units)`

Masses, states and spline softening lengths in internal units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | The internal unit system. |

* **Returns:**
  * **masses** (*numpy.ndarray*) – (n,) masses.
  * **states** (*numpy.ndarray*) – (n, 6) positions and velocities.
  * **softening** (*numpy.ndarray*) – (n,) spline-kernel lengths `h = 2.8 epsilon`.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### to_arrays

`to_arrays(prefix='bodies/')`

Serialise to a dict of NumPy arrays (for `.npz` files).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix for every key. |

* **Returns:**
  **arrays** – The bodies.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict) of str to numpy.ndarray


#### *classmethod* from_saved_arrays

`from_saved_arrays(arrays, prefix='bodies/')`

Rebuild from [`to_arrays()`](#to_arrays) output.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **arrays** | *mapping* *of* *str to numpy.ndarray* | The stored arrays. |
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix used when storing. |

* **Returns:**
  **system** – The bodies.
* **Return type:**
  [BodySystem](#class-bodysystem)

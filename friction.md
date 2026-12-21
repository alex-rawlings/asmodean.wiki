# Dynamical friction

Chandrasekhar dynamical friction on the bodies.

The drag is Chandrasekhar’s (1943) formula for a mass `M` moving at
velocity `v` through a static, isotropic Maxwellian background of density
`rho` and one-dimensional dispersion `sigma` (Binney & Tremaine 2008,
eq. 8.7):

```default
a_df = -4 pi G^2 M rho lnL / v^3 [erf(X) - 2X/sqrt(pi) exp(-X^2)] v,
X = v / (sqrt(2) sigma).
```

`rho(r)` and `sigma(r)` are radial profiles about the potential centre,
built here in one of three ways:

* [`DynamicalFriction.from_potential()`](#classmethod-from_potential) – from the analytical potential
  alone: the spherically averaged enclosed mass (Gauss’s theorem) gives
  `rho`, and the isotropic Jeans equation gives `sigma`;
* [`DynamicalFriction.from_particles()`](#classmethod-from_particles) – binned from simulation particles
  (e.g. a lanfear snapshot’s field particles);
* [`DynamicalFriction.constant()`](#classmethod-constant) – a uniform background.

`mode` sets how the drag acts on several bodies:

* `"system"` (default): the bodies are treated as one object. The drag force
  on their combined mass, moving with their centre-of-mass velocity at their
  centre of mass, is distributed among them in proportion to their masses –
  each body feels the same deceleration, which slows the group as a whole
  without disturbing its internal motion;
* `"individual"`: each body feels the drag of its own mass and velocity;
* `"pair"`: the drag acts on the relative orbit of every pair of bodies. For
  a pair of total mass `M = m_i + m_j` and relative velocity
  `v = v_j - v_i`, the relative deceleration `a_rel = a_df(M, v)` (with
  `rho` and `sigma` at the pair’s centre of mass) is split between the two
  in proportion to the other’s mass, `a_j = (m_i / M) a_rel` and
  `a_i = -(m_j / M) a_rel`. The two drag forces are then equal and opposite:
  the pair’s orbit decays while its centre of mass is unaffected (which
  `"system"` mode does not do, and `"individual"` mode does only through
  each body’s motion relative to the static background).

The Coulomb logarithm is a constant, or `"variable"` for
`lnL = 0.5 ln(1 + Lambda^2)` with `Lambda = b_max (v^2 + sigma^2) / (G M)`,
where `b_max = r` (the distance from the potential centre), or the pair’s
separation in `"pair"` mode.


### *class* DynamicalFriction

`DynamicalFriction(radius, density, dispersion, coulomb_logarithm=3.0, mode='system')`

Chandrasekhar dynamical friction from tabulated background profiles.

Profiles are interpolated linearly in log-log and held at their end values
outside the tabulated range.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (k,) strictly increasing, positive radii (physical length). |
| **density** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (k,) background density at `radius` (physical mass / length^3). |
| **dispersion** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (k,) background 1D velocity dispersion at `radius` (physical velocity). |
| **coulomb_logarithm** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Constant Coulomb logarithm (default 3), or `"variable"`. |
| **mode** | *{"system"* *,*  *"individual"* *,*  *"pair"}* *,* *optional* | How the drag is applied to several bodies (see the module docstring). |



#### *classmethod* constant

`constant(density, dispersion, coulomb_logarithm=3.0, mode='system')`

A uniform background.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **density** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Background density (physical units). |
| **dispersion** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Background 1D velocity dispersion (physical units). |
| **coulomb_logarithm** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Constant Coulomb logarithm, or `"variable"`. |
| **mode** | *{"system"* *,*  *"individual"* *,*  *"pair"}* *,* *optional* | How the drag is applied to several bodies. |

* **Returns:**
  **friction** – The friction model.
* **Return type:**
  [DynamicalFriction](#class-dynamicalfriction)


#### *classmethod* from_particles

`from_particles(positions, velocities, masses, n_bins=50, r_min=None, r_max=None, centre=(0.0, 0.0, 0.0), min_particles=20, coulomb_logarithm=3.0, mode='system')`

Spherically binned density and dispersion of simulation particles.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **positions** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (N, 3) particle positions (physical units, same frame as the potential). |
| **velocities** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (N, 3) particle velocities. |
| **masses** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (N,) particle masses. |
| **n_bins** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of logarithmic radial bins. |
| **r_min** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Radial range; default the 0.1 and 99.9 percentiles of the particle radii. |
| **r_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Radial range; default the 0.1 and 99.9 percentiles of the particle radii. |
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) centre of the profiles (the potential centre, default origin). |
| **min_particles** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Bins with fewer particles are dropped. |
| **coulomb_logarithm** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Constant Coulomb logarithm, or `"variable"`. |
| **mode** | *{"system"* *,*  *"individual"* *,*  *"pair"}* *,* *optional* | How the drag is applied to several bodies. |

* **Returns:**
  **friction** – The friction model.
* **Return type:**
  [DynamicalFriction](#class-dynamicalfriction)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no bin has enough particles.


#### *classmethod* from_particle_system

`from_particle_system(particles, **kwargs)`

Profiles from the field particles of a lanfear `ParticleSystem`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | *lanfear.ParticleSystem* | A prepared system; its `field` (everything except black holes) is binned. |
| **\*\*kwargs** |  | Forwarded to [`from_particles()`](#classmethod-from_particles). |

* **Returns:**
  **friction** – The friction model.
* **Return type:**
  [DynamicalFriction](#class-dynamicalfriction)


#### *classmethod* from_potential

`from_potential(potential, r_min, r_max, n_bins=64, n_directions=128, outer_factor=1000.0, central_mass=0.0, coulomb_logarithm=3.0, mode='system')`

Profiles implied by the analytical potential (isotropic Jeans model).

The spherically averaged enclosed mass follows from Gauss’s theorem,
`M(<r) = -r^2 <a_r> / G`, and gives `rho = (dM/dr) / (4 pi r^2)`.
The isotropic Jeans equation then gives the dispersion:

```default
rho sigma^2 (r) = int_r^inf rho(r') (-<a_r>(r')) dr',
```

integrated out to `outer_factor * r_max`, beyond which the
background is assumed negligible.

Point masses attached to the potential enter `M(<r)` (and so
`sigma`) but add density only inside their softening length.

When massive bodies (e.g. black holes integrated as bodies, and so
absent from the potential) sit at the centre, pass their mass as
`central_mass`: it deepens the Jeans equation’s potential well, so
`sigma` near them rises as `sqrt(G M / r)` as it does around a real
black hole. Without it the dispersion of a cuspy background falls to
zero at the centre, and the low-velocity drag rate (`~ rho /
sigma^3`) grows so large that the equations of motion become stiff.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*ExternalPotential*](potential.md#class-externalpotential) | The background potential (not `none()`). |
| **r_min** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Radial range of the tabulated profiles (physical length). |
| **r_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Radial range of the tabulated profiles (physical length). |
| **n_bins** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of logarithmic radii in `[r_min, r_max]`. |
| **n_directions** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Directions averaged over at each radius. |
| **outer_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | The Jeans integral runs to `outer_factor * r_max`. |
| **central_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Extra point mass at the centre (physical units) included in the Jeans equation (not in the density). |
| **coulomb_logarithm** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Constant Coulomb logarithm, or `"variable"`. |
| **mode** | *{"system"* *,*  *"individual"* *,*  *"pair"}* *,* *optional* | How the drag is applied to several bodies. |

* **Returns:**
  **friction** – The friction model.
* **Return type:**
  [DynamicalFriction](#class-dynamicalfriction)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the potential is the null potential.


#### to_core

`to_core(units)`

The C++ friction model in internal units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | The internal unit system. |

* **Returns:**
  **friction** – The C++ object.
* **Return type:**
  asmodean._core.DynamicalFriction


#### acceleration

`acceleration(mass, position, velocity, units)`

Chandrasekhar deceleration of one mass (physical units).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | The mass. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) position. |
| **velocity** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) velocity. |
| **units** | [*UnitSystem*](potential.md#class-unitsystem) | Unit system supplying G (any length/mass scale gives the same answer). |

* **Returns:**
  **acc** – (3,) acceleration.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### to_arrays

`to_arrays(prefix='friction/')`

Serialise to a dict of NumPy arrays (for `.npz` files).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix for every key. |

* **Returns:**
  **arrays** – The profiles and options.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict) of str to numpy.ndarray


#### *classmethod* from_arrays

`from_arrays(arrays, prefix='friction/')`

Rebuild from [`to_arrays()`](#to_arrays) output.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **arrays** | *mapping* *of* *str to numpy.ndarray* | The stored arrays. |
| **prefix** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Prefix used when storing. |

* **Returns:**
  **friction** – The friction model.
* **Return type:**
  [DynamicalFriction](#class-dynamicalfriction)

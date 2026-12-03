


# The Earth Around the Sun

Simulation of the **Sun–Earth–Moon** system using N-body gravitation in C. The program integrates the orbits of the three bodies over 10 years using the Velocity Verlet method and exports the trajectories to a CSV file that is visualized as a 2D animation in Python.

---
## Contact Information
- Author: Christian Iván Morales González
- Email: chrisimg06@gmail.com
- Modeling and Simulation
- Universidad Nacional Autónoma de México
---

## Project Structure

```
Asteroid-Impact-Probability/
├── src/
│   ├── main.c          # N-body integration of Sun-Earth-Moon, exports CSV
│   └── physics.c       # Velocity Verlet integrator, vectors, energies
├── include/
│   └── physics.h       # Structs (Vector3, Body), astronomical constants, prototypes
├── data/
│   └── trajectories.csv  # Positions of the 3 bodies for each simulated day
├── visualize_results.py  # 2D animation with matplotlib.animation.FuncAnimation
└── Makefile              # Compilation: gcc -O3 -Wall
```

---

## Physical Model

### N-Body Gravitation

The system is composed of the **Sun, Earth, and Moon**. The gravitational acceleration on any body `i` due to the others is:

$$
\mathbf{a}_i = G \sum_{j \neq i} m_j \, \frac{\mathbf{r}_j - \mathbf{r}_i}{\left|\mathbf{r}_j - \mathbf{r}_i\right|^3}
$$

All three bodies are integrated **mutually** at each time step using full N-body (`step_verlet_bodies`): the Sun perturbs the Moon, the Earth perturbs the Sun, etc. No body is fixed.

### Velocity Verlet Integrator

Each time step `Δt = 1 day (86 400 s)` applies the symmetric Verlet scheme:

$$
\begin{aligned}
\mathbf{r}(t + \Delta t) &= \mathbf{r}(t) + \mathbf{v}(t)\,\Delta t + \tfrac{1}{2}\,\mathbf{a}(t)\,\Delta t^2 && \text{(new position)} \\
\mathbf{a}(t + \Delta t) &= \mathbf{a}\big(\mathbf{r}(t + \Delta t)\big) && \text{(new acceleration)} \\
\mathbf{v}(t + \Delta t) &= \mathbf{v}(t) + \tfrac{1}{2}\,\big[\mathbf{a}(t) + \mathbf{a}(t + \Delta t)\big]\,\Delta t && \text{(new velocity)}
\end{aligned}
$$

Averaging the accelerations in the velocity update step is what distinguishes Velocity Verlet from simpler methods: it **conserves energy** over long periods without artificial dissipation.

### Initial Conditions

The Earth starts at the **perihelion** (closest point to the Sun) with the real elliptic orbital velocity. The velocity at perihelion is obtained from the conservation of Keplerian angular momentum:

$$
r_\text{peri} = a\,(1 - e) \qquad v_\text{peri} = \sqrt{\frac{G\,M_\odot\,(1+e)}{a\,(1-e)}}
$$

With eccentricity `e = 0.0167` and semi-major axis `a = 1 AU`:

| Body  | Initial position | Initial velocity |
|-------|-----------------|------------------|
| Sun   | (0, 0, 0) | (0, 0, 0) |
| Earth | perihelion: (1.471×10¹¹ m, 0, 0) | (0, ~30 287 m/s, 0) |
| Moon  | (Earth + 3.844×10⁸ m, 0, 0) | (0, v_earth + ~1 022 m/s, 0) |

The difference between perihelion (147.1 Mkm) and aphelion (152.1 Mkm) is 3.6% — physically correct but visually almost indistinguishable from a circle at solar scale, which is consistent with reality.

The Moon uses a circular orbital velocity (`v = √(G·M_earth/r_moon)`) since its real eccentricity (0.0549) is not the focus of this simulation.

---

### Compile and Simulate

```bash
make && ./main
```

Generates `data/trajectories.csv` with the positions of the 3 bodies at each of the 3 650 steps (10 years × 365 days).

### Visualize the Animation

```bash
python3 visualize_results.py
```

### Clean Binaries

```bash
make clean
```

---

## Program Output

```
Simulating Sun-Earth-Moon system: 10 years (3650 steps of 1 day)...

╔══════════════════════════════════════╗
║   SISTEMA SOL-TIERRA-LUNA            ║
╠══════════════════════════════════════╣
║  Duracion        : 10         anios  ║
║  Pasos           : 3650              ║
║  DT              : 1 dia (86400 s)   ║
╠══════════════════════════════════════╣
║  CONSERVACION DE ENERGIA             ║
║  E inicial : -2.679957e+33 J         ║
║  Error max : 0.000028     %          ║
║  Integrador: EXCELENTE (<0.01%)      ║
╚══════════════════════════════════════╝

Data saved in data/trajectories.csv
```

<img width="621" height="211" alt="Captura de pantalla 2026-12-02 a la(s) 8 44 02 p m" src="https://github.com/user-attachments/assets/a09d9f3b-d7f7-431c-9159-f602cf178b29" />


The energy conservation diagnostic verifies that the Velocity Verlet integrator is working correctly — an error < 0.01% over 10 years of simulation confirms that the orbits are physically reliable.

---

## Visualization

<img width="800" height="469" alt="animacion" src="https://github.com/user-attachments/assets/5e36058a-c220-4cd6-bb3e-113d130d8e37" />



The `visualize_results.py` animation shows two simultaneous panels:

| Panel | Content |
|---|---|
| **Left** — Heliocentric view | Sun at the center, Earth progressively tracing its orbit |
| **Right** — Geocentric reference frame | Earth fixed at the origin, Moon orbiting around it |

The Earth's trail accumulates from day 0, showing how many complete orbits it has completed. The Moon uses a 60-day sliding window to keep the image readable.

---

## Artificial Intelligence Used

The development of this project was assisted by IBM Bob, participating in the implementation of the Velocity Verlet integrator in C and the N-body function.

---

## Reference Data Sources

- **JPL Small-Body Database (SBDB)** — orbital elements with 1-sigma uncertainties:
  `https://ssd-api.jpl.nasa.gov/sbdb.api`

- **JPL Sentry System** — near-Earth objects monitored for possible impact:
  `https://ssd-api.jpl.nasa.gov/sentry.api`

- **JPL Horizons DE421** — ephemerides for the initial conditions of the Sun-Earth-Moon system.

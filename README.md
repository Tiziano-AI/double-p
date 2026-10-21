# Double Pendulum

An interactive double-pendulum simulation in one self-contained HTML file.
Watch the two masses move, change their physical parameters, and follow the
lower mass in a phase plot.

[Open the demo](https://double-p.tiziano.ai)

## Run locally

Open `index.html` in a modern browser. No build, package installation, account
or server is required; the page contains its own styles and JavaScript and
loads no external assets.

## Explore

- Drag either mass to set its angle. Release it to restart motion with zero
  initial angular velocity.
- Use **Pause** to hold the simulation and **Start** to resume it.
- Use **Reset** to restore the initial angles and clear the traces. The
  gravity, rod lengths and masses remain at their selected values.
- Adjust gravity, either rod length or either mass with the sliders.
- The phase plot shows the lower rod's angle against its angular velocity.
  On wider screens, the header also shows frame rate and energy drift.

## Model

The simulation uses a fixed-step, fourth-order Runge–Kutta integrator for an
ideal planar double pendulum with point masses and rigid, massless rods.
Angles wrap at ±π, and angular velocities are bounded for display stability.
Energy drift is relative to the latest restart or parameter change, not a
numerical-accuracy certification. This is an interactive visualization, not
a scientific measurement tool.

## Source

All implementation lives in [`index.html`](index.html): physical model,
integration, canvas rendering and controls. There are no bundled images,
fonts or runtime dependencies.

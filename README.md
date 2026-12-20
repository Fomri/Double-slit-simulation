# Interactive Double-Slit Simulation

An interactive, browser-based visualization of the laser double-slit experiment (Young's experiment). The report uses a dark, responsive interface and updates the simulated screen pattern, intensity graph, slit geometry, and key measurements in real time as parameters change.

## Live Report

Open `index.html` directly in a browser, or use GitHub Pages if enabled for this repository:

<https://fomri.github.io/Double-slit-simulation/>

## What the Report Shows

### Experiment modes

- **Two slits — full interference:** Displays the Fraunhofer diffraction envelope combined with the double-slit interference fringes.
- **Single slit — diffraction only:** Blocks the second slit and displays the single-slit diffraction pattern.
- **Which-way detector / perpendicular polarizers:** Models loss of interference as a sum of the two independent slit intensities.

### Adjustable parameters

- Slit width, `a`, in millimeters
- Center-to-center slit separation, `d`, in millimeters
- Laser wavelength, `λ`, in nanometers
- Distance from the slits to the screen, `L`, in meters
- Width of the visible screen region for zooming
- Screen brightness/gamma

All parameters are connected to both sliders and number fields. Presets are included for a normal setup and a slide-6-style example.

### Simulated outputs

1. **Screen pattern:** A horizontal, wavelength-colored visualization of the light reaching the screen.
2. **Intensity graph `I(y)`:** A plot of the actual intensity and the dashed single-slit diffraction envelope.
3. **Slit geometry:** A scaled cross-section showing the slit width and slit separation.
4. **Real-time calculations:**
   - Fringe spacing: `Δy = λL/d`
   - Central diffraction-envelope width: `w = 2λL/a`
   - Approximate number of fringes in the central envelope: `N ≈ 2d/a`

## Physical Model

The simulation converts the wavelength and screen distance to millimeters and evaluates the far-field position `y` using:

```text
sin(theta) = y / sqrt(L^2 + y^2)
```

The normalized single-slit diffraction envelope is:

```text
envelope(y) = sinc(beta)^2
beta = pi * a * sin(theta) / lambda
```

The double-slit interference factor is:

```text
interference(y) = cos(alpha)^2
alpha = pi * d * sin(theta) / lambda

I(y) = envelope(y) * interference(y)
```

The wavelength is converted into an approximate visible RGB color for the screen and controls.

## Overlapping-Slit Case

When `a >= d`, the slit widths overlap or merge geometrically. The report shows a warning and offers two interpretations:

- **Physical mode:** Treats the merged aperture as one wider slit of width `a + d`, removing the separate interference fringes.
- **Mathematical mode:** Retains the standard two-slit Fraunhofer formulas even though the nominal slit geometry overlaps.

This mode makes invalid or edge-case geometries visible rather than silently treating them as a normal pair of separated slits.

## Running Locally

No build step or package installation is required. Download or clone the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/Fomri/Double-slit-simulation.git
cd Double-slit-simulation
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Implementation

The report is implemented as a single static HTML page:

- HTML and Tailwind CSS for the responsive interface
- Vanilla JavaScript for parameter binding and state updates
- Canvas 2D for the screen pattern, intensity graph, ruler, and slit diagram
- HiDPI rendering for sharper plots on high-resolution displays

## Files

- `index.html` — complete interactive simulation, physics calculations, and visualization
- `README.md` — overview of the report and its physical model

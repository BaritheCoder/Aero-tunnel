# Modular 3D-Printed Desktop Wind Tunnel

![Wind tunnel](images/tunnel_render.png)

This is a desktop, 3D-printed wind tunnel for visualising how air flows around wings and other small models. Air is drawn in, straightened and sped up before it passes through the test chamber, then leaves through the fan section.

The design is fully modular. Each section is a separate part held in place by simple brackets, so the tunnel can be assembled, taken apart, repaired or upgraded without rebuilding the whole thing.

I made it to be easy to print and as cheap as possible, which makes it a good fit for schools, hobbyists and anyone curious about aerodynamics.

## How it works

![Exploded view](images/tunnel_exploded.png)

| Section | What it does |
|---|---|
| Honeycomb | Straightens the incoming air (8 mm hexagonal cells) |
| Settling chamber | Lets the air calm down before it speeds up |
| Contraction | Narrows from 200 × 200 mm to 100 × 100 mm, so the air speeds up about 4 times |
| Test chamber | Holds the model, with a clear window at the front and a slot on top |
| Fan cone | Connects the chamber to an 80 mm fan that pulls the air through |

The back wall of the test chamber has an 80 mm opening that takes one of two press-fit plugs:

- **Smooth plug:** sits flush with the wall when nothing is mounted.
- **Rotating mount:** holds a wing or model and sets its angle with a dial on the outside.

## Specifications

| | |
|---|---|
| Overall length | 570 mm, without the fan |
| Test chamber | 100 × 100 mm inside, 200 mm long |
| Contraction ratio | 4:1 |
| Window | 2 mm Plexiglass, 185.6 × 98.6 mm |
| Angle dial | Marked every 5°, readable to 1° |
| Fan | 80 mm, 71.5 mm hole spacing |
| Largest printed part | Contraction, 218 × 218 × 200 mm |

## What you need

### Printed parts

Files are in [`stl/`](stl). The number at the end of each name is how many to print.

| Part | Quantity |
|---|---|
| [Honeycomb](stl/honeycomb_x1.stl) | 1 |
| [Settling chamber](stl/settling_chamber_x1.stl) | 1 |
| [Contraction](stl/contraction_x1.stl) | 1 |
| [Chamber half A, pins](stl/chamber_half_A_pins_x1.stl) | 1 |
| [Chamber half B, holes](stl/chamber_half_B_holes_x1.stl) | 1 |
| [Fan cone](stl/fan_cone_x1.stl) | 1 |
| [Large bracket](stl/large_bracket_x4.stl) | 4 |
| [Small bracket](stl/small_bracket_x4.stl) | 4 |
| [Smooth plug](stl/plug_smooth_x1.stl) | 1 |
| [Mount housing](stl/mount_housing_x1.stl) | 1 |
| [Mount rotor](stl/mount_rotor_x1.stl) | 1 |
| [Mount dial](stl/mount_dial_x1.stl) | 1 |

Editable [STEP files](step) are included for every part. The [full assembly](wind_tunnel_assembly.glb) can be opened in any GLB viewer.

### Hardware

| Item | Quantity | Used for |
|---|---|---|
| Arctic S8038-7K fan (80 × 80 × 38 mm, 12 V, 10K RPM) | 1 | Pulling air through |
| 12 V DC power supply, 2 A or more | 1 | Powering the fan |
| 12 V PWM fan controller, 4-pin | 1 | Setting the fan speed |
| M4 × 50 screw and nut | 4 | Mounting the fan |
| M4 × 12 screw and nut | 8 | Brackets |
| M3 × 10 screw | 3 | Joining the dial to the rotor |
| M3 × 8 screw | 1 | Locking the angle |
| M4 × 25 screw | 1 | Holding the model |
| 2 mm Plexiglass, 185.6 × 98.6 mm | 1 | Window |
| Two-part epoxy or super glue | 1 | Chamber joint |

## Printing

Everything has been designed with a 0.2mm tolerance and every part has been optimised to be printed without supports


## Future improvements i plan on doing

The tunnel currently shows the flow but doesn't measure it. The main goal for the next version is to turn it into a measuring instrument.

### 1. Air speed and pressure

- [ ] **Pitot-static probe** through the top slot to measure air speed in the test chamber
- [ ] **Wall pressure taps**, small flush holes with tubing, before and after each section
- [ ] **Differential pressure sensors** to measure pressure drops across the honeycomb, contraction and chamber
- [ ] **Temperature and air pressure sensor** (such as a BME280) to calculate air density
- [ ] **Movable probe** to map the speed across the chamber and check that the flow is even

Air speed comes from the pressure difference measured by the Pitot probe:

```
v = sqrt(2 × Δp / ρ)      ρ ≈ 1.2 kg/m³ at room temperature
```

| Air speed | Pressure difference |
|---|---|
| 2 m/s | 2.4 Pa |
| 5 m/s | 15 Pa |
| 10 m/s | 60 Pa |

These pressures are very small, so the sensor needs a low range, such as the ±125 Pa version of the Sensirion SDP810. Common sensors with a range of several kPa won't be sensitive enough.

### 2. Lift and drag

- [ ] **Force balance** with small load cells and HX711 amplifiers, built into a new back-wall plug
- [ ] **Pressure-tapped wing** to measure how pressure changes over its surface

### 3. Control and data

- [ ] **Microcontroller** (such as an ESP32) to read all the sensors
- [ ] **Fan speed control** that holds a chosen air speed
- [ ] **Live display and data logging** to CSV
- [ ] **Motorised angle control** with a stepper motor, for automatic angle sweeps

### 4. Flow quality and visualisation

- [ ] **Mesh screens** in the settling chamber to reduce turbulence
- [ ] **Longer fan cone** or a stronger fan for higher speeds
- [ ] **Gaskets** at the joints and a cover for the top slot
- [ ] **Smoke rake** to make evenly spaced smoke lines
- [ ] **LED lighting** and a matt black background for clearer photos

### 5. More modules

- [ ] Ready-made test models: wing sections, cylinder, sphere and car shape
- [ ] Test chambers in other sizes that use the same brackets

## Contributing

Ideas, fixes and photos of your own build are welcome. Please open an issue or a pull request.

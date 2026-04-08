# VTU-to-OpenVDB-USD Pipeline Design

**Date:** 2026-04-08
**Goal:** PoC pipeline that takes PhysicsNeMo datacenter model inference output (.vtu) and visualizes the temperature field as an OpenVDB volume inside the existing container.usd scene in Omniverse.

**Scope:** Proof of concept. Physical accuracy is explicitly out of scope — the model was trained on 35-55 racks / 40m hot aisles, while the target scene has 8 racks / 7.17m. The goal is to validate the full data pipeline end-to-end.

---

## Context

### Model output (inference.py)

- Grid: `(960, 96, 80)` voxels
- Physical bounds: `x: [0, 40m], y: [-3.95, 0.05m], z: [0, 3.2m]`
- 5 output channels: `u_x, u_y, u_z, T (temperature), p (pressure)`
- Plus `wallDistance (SDF)` and `mask` as auxiliary channels
- Format: VTU (VTK Unstructured Grid) with point data arrays
- All values are normalized: `x_norm = (x - mean) / std`
- Normalization stats: `T: mean=39, std=4` (so raw T ~ 35-43 degrees C)

### USD scene (container.usd)

- File: `/Users/happydog/Downloads/container.usd` (75MB, crate format)
- Also at: `/Users/happydog/agaruda/physicsnemo/examples/cfd/datacenter/container.usd`
- `metersPerUnit = 1`, `upAxis = "Y"`
- Scene bounding box: `X: [-78781, 6075], Y: [-23183, 6438], Z: [-146, 6375]`
- Coordinate units appear to be millimeters despite metersPerUnit=1
- Physical layout: 8 racks, hot aisle ~7.17m x 3.47m x 2.61m
- 3772 meshes, 190+ RACK1_* prims (sub-components of 8 physical racks)
- Viewer: NVIDIA Omniverse (Kit-based app)

---

## Pipeline Design

### Architecture

```
Step 1               Step 2                Step 3
────────             ────────              ────────
Read .vtu        →   Write .vdb        →   Author USD layer
numpy arrays         OpenVDB grid          Volume prim + material
denormalize T        affine transform      reference .vdb
                     to USD coords         colormap shader
```

Single Python script: `vtu_to_usd_thermal.py`

### Step 1: Read VTU and extract temperature field

Read the .vtu file using VTK Python bindings. Extract the `T_pred` array and reshape to `(960, 96, 80)`. Denormalize using the known statistics:

```
T_celsius = T_norm * 4 + 39
```

Also extract `mask` to zero out solid regions.

Input: `.vtu` file path (output of inference.py)
Output: `T_field` numpy array `(960, 96, 80)`, `mask` array same shape

### Step 2: Write OpenVDB with coordinate transform

Convert the temperature numpy array to an OpenVDB FloatGrid. Apply an affine transform that maps the model's voxel grid to the hot aisle region in USD scene coordinates.

**Coordinate mapping (affine transform):**

The model grid indices `(i, j, k)` where `i in [0,959], j in [0,95], k in [0,79]` need to map to the USD scene's hot aisle bounding box. The hot aisle bounding box must be manually specified or derived from the RACK prim positions.

For PoC, the hot aisle bounding box in USD coordinates will be a configuration parameter:

```python
# User-provided hot aisle bounds in USD scene coordinates
# These need to be measured from the USD scene
hot_aisle_bbox = {
    "x_min": ...,  "x_max": ...,   # along rack row
    "y_min": ...,  "y_max": ...,   # vertical (upAxis=Y)
    "z_min": ...,  "z_max": ...,   # across aisle
}
```

The OpenVDB grid transform maps voxel `(i,j,k)` to USD world coordinates:

```
usd_x = x_min + i * (x_max - x_min) / 959
usd_y = y_min + k * (y_max - y_min) / 79    # k→Y because upAxis=Y
usd_z = z_min + j * (z_max - z_min) / 95
```

Note axis remapping: the model's z-axis (height, index k, 80 voxels) maps to USD's Y-axis (upAxis=Y). The model's y-axis (width, index j, 96 voxels) maps to USD's Z-axis.

Mask out solid regions: set `T_field[mask == 0] = 0` so OpenVDB stores them as background (invisible).

Output: `thermal_field.vdb` file with one grid named "temperature"

### Step 3: Author USD overlay layer

Create a new USD layer (not modify container.usd) that adds:

1. A `Volume` prim referencing the .vdb file
2. A volume material with temperature-to-color mapping (blue → red ramp)
3. Opacity control so the volume is semi-transparent over the rack geometry

```
/World/ThermalOverlay           (Xform — positioned at hot aisle origin)
/World/ThermalOverlay/Volume    (Volume prim — references thermal_field.vdb)
/World/ThermalOverlay/Material  (Volume shader — colormap + opacity)
```

The output USD layer is designed to be composed on top of container.usd:
- Open container.usd in Omniverse
- Add the thermal overlay layer as a sublayer

Output: `thermal_overlay.usda` (text format for debuggability)

---

## Axis Mapping Detail

```
Model space          USD space (upAxis=Y)
──────────           ────────────────────
x (960) = aisle length    →  X or Z (along rack row)
y (96)  = aisle width     →  Z or X (across aisle)
z (80)  = aisle height    →  Y (vertical)
```

The exact mapping depends on the rack row orientation in the USD scene. This will be determined by inspecting RACK prim positions and provided as a configuration.

---

## Dependencies

- `pyopenvdb` — Python bindings for OpenVDB (write .vdb files)
- `vtk` — Read .vtu files (already in PhysicsNeMo requirements)
- `pxr` (OpenUSD Python) — Author the USD overlay layer (available via `usdcat` on this system)
- No Omniverse Kit SDK required for authoring; viewing is in Omniverse

### Install

```bash
pip install pyopenvdb
# vtk and pxr should already be available
```

---

## Configuration

All user-adjustable parameters in one config dict at the top of the script:

```python
config = {
    "vtu_path": "results_35.0_40000_1750.0_2900.vtu",
    "vdb_output": "thermal_field.vdb",
    "usd_output": "thermal_overlay.usda",
    
    # Denormalization
    "T_mean": 39.0,
    "T_std": 4.0,
    
    # Hot aisle bounding box in USD scene coordinates
    # Must be measured from container.usd RACK positions
    "hot_aisle_x_min": ...,
    "hot_aisle_x_max": ...,
    "hot_aisle_y_min": ...,  # vertical min (floor)
    "hot_aisle_y_max": ...,  # vertical max (ceiling)
    "hot_aisle_z_min": ...,
    "hot_aisle_z_max": ...,
    
    # Axis mapping: which model axis maps to which USD axis
    "model_x_to_usd": "X",   # or "Z"
    "model_y_to_usd": "Z",   # or "X"  
    "model_z_to_usd": "Y",   # always Y (height → upAxis)
    
    # Visualization
    "colormap_min_temp": 25.0,  # celsius, blue
    "colormap_max_temp": 50.0,  # celsius, red
    "volume_opacity": 0.3,
}
```

---

## What this design does NOT include

- Model retraining for the 8-rack geometry
- Real-time inference inside Omniverse (Kit extension)
- Blueprint integration
- Velocity field visualization (arrows/streamlines)
- Automated hot aisle bounding box detection from USD

---

## Upgrade path

Once this PoC works:

1. **Improve accuracy:** Retrain the model with 8-rack / 7m OpenFOAM data, then swap the .vtu input
2. **Automate bbox:** Write a script to automatically detect hot aisle bounds from RACK prim positions
3. **Real-time:** Convert the script into an Omniverse Kit extension that runs inference on GPU and updates the VDB live
4. **Multi-field:** Add velocity streamlines, pressure isosurfaces

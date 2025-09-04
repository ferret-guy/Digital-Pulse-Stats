# DigitalPulseStats : Extended Pulse Measurements

This is a fork of: https://github.com/ferret-guy/Digital-Pulse-Stats

This extension adds custom **digital measurements** to Saleae Logic 2, including:

- **Positive and Negative Pulses** stats:
  - Minimum duration of pulses
  - Relative time of minimum pulse
  - Maximum duration of pulses
  - Relative time of maximum pulse
  - Mean (normal and IQR filtered) of pulses
  - Number of pulses above means
- **Duty Cycle** (Mean, Min, Max) 
- **Frequency** (Mean, Min, Max)

## Installation

1. **Save** this repo (containing `extension.json`, `DigitalMeasurement.py`, and this `README.md`) into your computer.
2. **Open** Saleae Logic 2, go to **Extensions** → **Local** → **Add Local Extension**.  
3. Select the `extension.json` and click OK.

## Usage

1. **Capture** a digital signal.  
2. **Select** a time region on the timeline.
3. In the **Measurements** panel (right side), click **Add Measurement**.  
4. Find **“Extended Pulse Measurements”** and choose the metrics you want to view.  
5. See the results in the measurements list.
6. Please note that the "@t" time values ​​are offsets from the first edge.

Enjoy analyzing your digital signals!
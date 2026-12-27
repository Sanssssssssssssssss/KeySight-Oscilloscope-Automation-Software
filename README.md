<p align="center">
  <img src="./docs/media/wordmark.svg" width="334" alt="">
</p>

<h1 align="center">Keysight Automation Studio</h1>

<p align="center">
  <img src="./docs/media/trigger.webp" width="100%" alt="A probe touches a test point as multiple oscilloscope captures align at the trigger edge.">
</p>

<p align="center">
  <strong>Set up the measurement once. Run it again at the bench.</strong><br>
  Build a capture sequence offline in the Windows Qt app, then connect a Keysight oscilloscope over VISA.
</p>

<p align="center">
  <a href="#quick-start"><strong>Start on Windows</strong></a> &nbsp;·&nbsp; <a href="#product-tour">Product tour</a> &nbsp;·&nbsp; <a href="#configuration">Presets</a>
</p>

## Product Tour

<p align="center">
  <a href="docs/images/ui-home.png"><img src="docs/images/ui-home.png" width="386" alt="Home shows the instrument target and workspace."></a>
  <a href="docs/images/ui-capture.png"><img src="docs/images/ui-capture.png" width="386" alt="Waveform Capture shows the channels and measurements."></a>
</p>

Choose a workspace in **Home** and select the channels in **Capture**. Both screenshots show the scope disconnected. Live capture becomes available after you connect.

<p align="center">
  <a href="docs/images/ui-script-editor.png"><img src="docs/images/ui-script-editor.png" width="386" alt="Script Editor with a Start, Wave Cap and End sequence."></a>
  <a href="docs/images/ui-runner.png"><img src="docs/images/ui-runner.png" width="386" alt="Script Runner ready to open a saved package."></a>
</p>

The editor shows a three-step sequence, **Start → Wave Cap → End**. Save the package with its presets and open the folder in **Runner**.

Use `main.py` for the Qt client. The legacy Tk client remains available in `main_tk.py`.

## Workflow

```mermaid
flowchart LR
    A[Launch Keysight Automation Studio] --> B[Connect scope or stay offline]
    B --> C[Set VISA, timeout, workspace defaults]
    C --> D{Choose workflow}
    D --> E[Waveform Capture]
    D --> F[Axis Control]
    D --> G[Script Editor]
    E --> H[Export CSV / Excel / PNG / JSON]
    F --> I[Save reusable axis preset]
    G --> J[Create script package]
    J --> K[Run Script]
    K --> L[Batch Process repeated runs]
    H --> M[Measurements package]
    I --> M
    L --> M
```

## Core Capabilities

### Bench connection and offline mode

- Connect to a Keysight instrument through VISA.
- Keep working in offline mode when the oscilloscope is unavailable.
- Reconnect from the global status bar without leaving the current page.

### Waveform capture

- Select active channels and measurement items.
- Visualize the latest capture in-app.
- Export waveform bundles with measurement results.
- Reuse saved defaults from the shared `configs/` directory.

### Axis control

- Tune timebase, marker placement, and per-channel scale/position.
- Save presets for reuse across future sessions.
- Apply live settings only when a scope is connected.

### Script packaging

- Build ordered automation sequences instead of drag-and-drop canvases.
- Save a script package with its own `sequence.json` and `configs/`.
- Hand off directly to the runner page.

### Batch post-processing

- Consolidate repeated run folders into a final measurements package.
- Reduce manual merging after large bench sweeps.

## Application Structure

```text
KeysightSoftware/
|- main.py                      # Qt entrypoint
|- main_tk.py                   # legacy Tk entrypoint
|- keysight_software/
|  |- qt_app/                   # active desktop client
|  |- ui/                       # legacy Tk UI
|  |- device/                   # oscilloscope communication
|  |- utils/                    # waveform export helpers
|  |- paths.py                  # bundled resource + writable config paths
|- configs/                     # shared editable defaults
|- docs/images/                 # README screenshots
|- tests/                       # smoke tests + utility tests
```

## Quick Start

### Option 1: Run the packaged Windows build

1. Download the Windows standalone release asset.
2. Launch `KeysightSoftware.exe`.
3. If you need live instrument control, install NI-VISA or Keysight IO Libraries first.

### Option 2: Run from source

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python .\main.py
```

## Requirements

### Runtime

- Windows
- Keysight or NI VISA runtime for live instrument communication

### Python dependencies

- `PySide6`
- `PyVISA`
- `matplotlib`
- `numpy`
- `pandas`
- `openpyxl`
- `Pillow`

Install with:

```powershell
python -m pip install -r requirements.txt
```

## Packaging

The application is packaged with PyInstaller. The current release build is a standalone single-file Windows executable, and the frozen runtime keeps bundled resources separate from user-writable config data.

Build locally with:

```powershell
python -m PyInstaller build.spec --noconfirm --clean
```

## Configuration

Shared application defaults live in `configs/`:

- `axis_config.json`
- `waveform_config.json`
- `measurement_config.json`
- `script_editor_state.json`

Script packages created from the editor carry their own local `configs/` folder so a saved sequence can travel with the exact presets it depends on.

## Testing

The repository includes smoke tests for both the Qt shell and the legacy Tk compatibility layer, plus utility coverage for waveform export and frozen path handling.

Run the test suite:

```powershell
python -m unittest discover -s tests -v
```

## Notes

- The Qt client is the primary interface now.
- The Tk client remains available only for compatibility.
- If no oscilloscope is connected, the app still supports offline configuration, script editing, and package review workflows.
- The packaged Windows build is currently the primary release target.

## Project Description

Keysight Automation Studio is a Windows-first automation workstation for Keysight oscilloscopes. It is designed for lab users who want a cleaner path from instrument connection to data capture, reusable presets, scripted execution, and exportable measurement results without constantly switching between raw scripts and manual bench operations.

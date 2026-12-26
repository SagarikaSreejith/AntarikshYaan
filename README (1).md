# Drone Assembly

A SolidWorks drone assembly, plus a small Python tool that reads it without
SolidWorks, lists its components and reports missing part files.

## Setup

Requires Python 3.8 or later. No third-party packages.

    git clone https://github.com/OWNER/REPO.git
    cd REPO

## Usage

    python -m drone_inspector cad/Drone_Assembly.SLDASM

Use `--parts-dir FOLDER` if the parts are stored elsewhere. The output is JSON.
Exit code: 0 = all files found, 1 = files missing, 2 = unreadable input.

From Python:

    from drone_inspector import analyze
    report = analyze("cad/Drone_Assembly.SLDASM")

## Tests

    python -m unittest discover -v

## Layout

| Path | Purpose |
| --- | --- |
| `drone_inspector/` | reader, BOM builder, API and CLI |
| `tests/test_api.py` | unit tests |
| `docs/ARCHITECTURE.md` | design notes |
| `cad/` | assembly and part files |
| `metadata.json` | project name and description |

## Opening in SolidWorks

The part files must sit alongside the assembly. Export them with
File > Pack and Go (include Toolbox components) into `cad/`.

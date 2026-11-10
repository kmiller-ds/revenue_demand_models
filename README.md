# Revenue Demand Models

This repository contains the Local and USAT digital mixer budget notebooks.
Both notebooks use the same Python environment managed with [uv](https://docs.astral.sh/uv/).

## Set up the environment

Install uv, then run these commands from the repository root:

```powershell
uv sync
uv run python -m ipykernel install --user --name mixer_kernel --display-name "Python (mixer_kernel)"
```

In VS Code, open either notebook and select the `Python (mixer_kernel)` kernel.

## Notebooks

- `Local/Local_digital_mixer_model_2027_Budget-w_pgviews.ipynb`
- `USAT/USAT_digital_mixer_model_2027_Budget-w_pgviews.ipynb`

The notebooks may also require access to Google Cloud resources and source
workbooks that are not included in this repository. Configure Google Cloud
authentication and provide required source files separately; do not commit
credentials or data files.

Before publishing notebook changes, review saved cell outputs and any
machine-specific paths or internal resource names.

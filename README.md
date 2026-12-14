# Apple & Cotton Leaf Disease Detection

This folder contains Apple and Cotton leaf-classification experiments, model artifacts, datasets, and a Streamlit inference app.

## Run the app

The runnable app is in [`Cotton& apple app/Cotton& apple/`](Cotton%26%20apple%20app/Cotton%26%20apple/). On Windows, open that folder and double-click `run_app.bat`. It creates a Python 3.12 virtual environment, installs the required packages on first launch, and starts the dashboard. The detailed setup guide is in that app folder's `README.md`.

When Streamlit starts, open <http://localhost:8501>. Select Apple or Cotton, upload a JPG/PNG leaf photo, and review the model's class scores.

## Project layout

- `Cotton& apple app/Cotton& apple/` — self-contained Streamlit app, trained models, requirements, launcher, and app README. This is the recommended folder to use as the GitHub repository root.
- `APPLE/` — Apple model experiments and notebooks.
- `Cotton (2)/` — Cotton model experiments and notebooks.
- `APPLE.zip`, `Cotton (2).zip` — large dataset/archive files; not required to run the app.

## Important

The dashboard provides experimental image screening, not a confirmed plant diagnosis. Verify results with an agricultural expert before making treatment decisions. Check the original authors' usage rights before redistributing models or datasets.

For GitHub, use the self-contained app folder above rather than uploading this entire parent folder: the parent contains large data archives and training assets that are not required for inference.

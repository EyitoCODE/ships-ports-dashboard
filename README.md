# Ships and ports in Canada

A public Python dashboard for exploring Canadian port and marina references and
experimental ship predictions from Sentinel-2 imagery.

- Start with facility references and select an area for live analysis.
- Filter 1,396 published facility references.
- Inspect predictions and download PNG, CSV, GeoJSON, and metadata.
- Use the assistant to navigate, set dates and thresholds, run detection, adjust
  imagery and layers, rank detections, filter facilities and prepare downloads.
- Run the existing vessel detector on a small area when the host has configured
  Earth Engine access.

## Deployment

Deploy `code/app.py` on Streamlit Community Cloud using a Python version supported by the pinned CPU dependencies. The existing host loaded the model under Python 3.14.
Python dependencies are in `code/requirements.txt`.

The host sets `OPENROUTER_API_KEY` in the app's private secret settings.
Chat requests use `openrouter/free`, with the provider's free usage limits.
For unattended live imagery, also configure `EE_PROJECT` and
`EE_SERVICE_ACCOUNT_JSON`. Visitors use the application without their own
service accounts or API keys. The service account has Earth Engine Resource Viewer, Service Usage Consumer, and a custom role containing only `earthengine.thumbnails.create` for image downloads. Google currently marks this custom-role permission as Testing.

The original preserved detector checkpoint downloads on the first live request
and is verified against its SHA-256. Facility references are available before live analysis. Predictions and downloads appear only after a successful live request. No precomputed detection outputs are bundled in this deployment.

## Provenance

The [course project](https://github.com/AdityaR28/OSS4008A---Introduction-to-Remote-Sensing-and-Applications/tree/main/students/oritse-tsegbemi_eyito)
contains the Colab notebooks, training and evaluation history, data provenance,
and weekly progress log. This repository contains the visitor application's
deployment files.

Facility records use Statistics Canada ODI v2 and a separately attributed Yukon
park dock reference under the applicable government open licences.
The detector's original training data are the
[SEN2MS Vessel Bounding Boxes dataset](https://doi.org/10.5281/zenodo.15571607).
Predictions remain experimental and require independent Canadian validation.

## Hosted checks

On November 29, 2026, live Halifax and Vancouver requests completed with 6 and 20 predictions at confidence 0.55. The acquisitions were July 26 and August 12, 2025. The Halifax metadata export downloaded successfully. These checks establish that hosted imagery retrieval and inference work; Canadian accuracy still needs independent evaluation. The free host can sleep after inactivity; visitors can wake it using the displayed button.

## Colab-first final delivery — December 5

The canonical course notebook now contains the commented Python implementation. Its export cell produces `ships_ports.py`; `app.py` imports this same implementation and stays in a separate browser tab. The notebook and deployment companion are synchronized by a regression check. `code/` contains only `project.ipynb`, `ships_ports.py`, `app.py`, and `requirements.txt`.

The complete assessment, reports, Canva poster export and research inputs belong to the course project folder. The deployment mirror serves the public dashboard; the notebook checks out the full course folder when run in Colab. Host secrets remain in private Streamlit settings. Locations remain configured through `data/project_config.json`.

## Image display

The map uses a clean source-derived, tone-mapped preview with separate vector prediction boxes. Analyse → Image display adjusts brightness, contrast and light sharpening, with optional sharp confidence labels. These changes do not rerun inference or change predictions. New live runs include a clean-image download alongside the original annotated export. Reprocess older results to obtain the clean preview; Sentinel-2 detail remains 10 m per pixel.

## Assistant commands

The assistant can filter facilities, select a preset or listed facility, set dates and detection settings, run live analysis, adjust image display and layers, rank detections, and prepare downloads. Up to eight commands and one live analysis are accepted per message. The app validates all arguments, runs settings before inference, reports actual outcomes, and stops dependent commands after a failure. Credentials remain server-side. Manual controls mirror assistant changes. No saved detections or arbitrary-code tools are available.

Actual tool outcomes are returned to the model to finish remaining steps, with a four-round limit and protection against repeated analysis. Provider errors retain completed commands.

## Current verification

The shared course assessment passes 46 checks; the deployment copy passes 21 dashboard/assistant checks. The December 5 hosted command sequence selected Vancouver, applied July 2025 settings, ran analysis, listed the five highest-confidence detections and prepared a verified GeoJSON download. Current evidence and dated historical material are maintained in the course project.

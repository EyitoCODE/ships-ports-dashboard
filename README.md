# Ships and ports in Canada

A public Python dashboard for exploring Canadian port and marina references and
experimental ship predictions from Sentinel-2 imagery.

- Open a saved Halifax or Vancouver example immediately.
- Filter 1,396 published facility references.
- Inspect predictions and download PNG, CSV, GeoJSON, and metadata.
- Ask the OpenRouter-powered assistant about the displayed result, select an
  example through chat, or filter the reference layer.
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
and is verified against its SHA-256. Saved demonstrations open independently of
the live imagery and chat services.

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

## Shared-source refactor

The course project is the canonical source. The public runtime uses the same detector, observation pipeline, coordinate/date validation and location configuration. `data/project_config.json` defines presets and examples; adding a harbour does not require another Python module. Training, notebook widgets and PDF rendering remain in the course repository and are absent from the runtime requirements.

Runtime modules: `app`, `public_backend`, `detection`, `observation`, `detector`, `geometry`, `file_utils`, `project_config`, `national_data`, and `project_chat`. The preserved checkpoint and saved case-study exports are unchanged. The current public regression tests are in `tests/`.

## Shared-source refactor

The course project is the canonical source. The public runtime uses the same detector, observation pipeline, coordinate/date validation and location configuration. `data/project_config.json` defines presets and examples; adding a harbour does not require another Python module. Training, notebook widgets and PDF rendering remain in the course repository and are absent from the runtime requirements.

Runtime modules: `app`, `public_backend`, `detection`, `observation`, `detector`, `geometry`, `file_utils`, `project_config`, `national_data`, and `project_chat`. The preserved checkpoint and saved case-study exports are unchanged. The current public regression tests are in `tests/`.

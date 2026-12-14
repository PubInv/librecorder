# Architecture overview

This page describes how Librecorder is built today, based on the code on `main`. For the long-term vision, see the diagrams at the end.

## Components

| Component | Where | What it does |
|---|---|---|
| Web server | `Software/WebApp/app.py` | A single Flask app. Serves the dashboard and a JSON API for cases, files, tags, models, model runs, studies and model submissions. |
| Database | `Software/WebApp/models.py`, `Software/WebApp/openlims.db` | SQLite via Flask-SQLAlchemy. Two tables: `Case` and `TestResult`. (`instance/openlims.db` is unused.) |
| File storage | `Software/WebApp/uploads/<case_id>/` | Uploaded images and text notes, one folder per case, plus a `meta.json` with the case's metadata and tags. |
| Tag registry | `Software/WebApp/tag_registry.json` | The list of known tags, managed from the `/register_tag` page. |
| Classifier plugins | `Software/processing/*.py` | One Python file per model: its ID, name, tags and a local `run()` function. Discovered automatically by the server. |
| Model inference | `runpod-test/handler.py` | Dashboard model runs execute on [RunPod](https://www.runpod.io/) (a cloud GPU service), not on the web server. |
| Job tracker | `RUN_JOBS` in `app.py` | Progress and per-image results of dashboard model runs, kept in memory. |
| Model submissions | `Software/WebApp/model_submissions/<submission_id>/` | Model packages uploaded from `/upload_model`, waiting for review. |
| Public studies | `Software/WebApp/public_projects/<project_id>.json` | Saved studies (question, case, models, runs) that can be reopened in the dashboard. |
| Dashboard | `Software/WebApp/templates/`, `static/` | The browser UI (HTML/CSS/JS). |
| Desktop upload client | `Software/WebApp/upload_pic.py` | A small tkinter tool that picks a file and uploads it to the server (still points at the old live server address by default). |

The live instance at [librecorder.org](https://librecorder.org) is deployed from `main`.

## How a model run works

```mermaid
flowchart LR
    U[Browser / client] -->|POST /upload| A[Flask app]
    A -->|save file| F[(uploads/case_id/)]
    A -->|create Case row| D[(SQLite)]
    U -->|POST /start_model_run| A
    A -->|check tags| P[processing/*.py]
    A -->|one request per image| R[RunPod]
    R -->|GET /cases/case_id/filename| A
    R -->|result dict| A
    A -->|store aggregate as TestResult| D
    U -->|GET /job_status/job_id| A
```

1. A client uploads an image (`POST /upload`). The server saves it under `uploads/<case_id>/` and creates a `Case` row if the case is new. Uploading with tags also fills in default metadata in the case's `meta.json` (see [Compatibility](#compatibility)).
2. The client starts a run (`POST /start_model_run` with `case_id` and `model_id`). The server finds the plugin whose `MODEL_ID` matches and checks the case's tags against the plugin's `MODEL_TAGS`. It refuses the run if they don't match, if the case has more than 100 images, or if 2 runs are already in progress.
3. A background job sends each image's public URL to RunPod. RunPod downloads the image, runs the model, and returns a result dictionary.
4. The dashboard follows progress with `GET /job_status/<job_id>`, which includes the per-image results. When the job finishes, an aggregate (the average of `mean_pixel`, and counts of each `classification`) is stored as JSON in one `TestResult` row. If there is nothing to aggregate, the per-image results are stored instead.

Because RunPod has to download the images, dashboard runs only work on a server that RunPod can reach and that has RunPod credentials (`Software/WebApp/secrets/secrets.txt`, never committed). On a local computer, use `POST /process` instead: it runs a plugin's `run()` on the server itself, on one image at a time, and stores the result.

## Classifier plugins

A plugin is any `.py` file in `Software/processing/` that defines:

| Name | Type | Purpose |
|---|---|---|
| `MODEL_ID` | str | Unique ID used to select the model (e.g. `dark_light_v1`). Defaults to the file name. |
| `MODEL_NAME` | str | Human-readable name shown in the UI. Defaults to the file name. |
| `MODEL_TAGS` | dict | What data the model expects, used for the [compatibility](#compatibility) check. Optional. |
| `run(image_path)` | function → dict | Analyses one image and returns a dictionary of results. |

The server discovers plugins by scanning `processing/*.py` each time `/models`, `/compatibility` or `/start_model_run` is called. It skips files starting with `_` and files that fail to import (for example because `torch` is not installed). `/models` also skips files without `run()`.

**A plugin's `run()` is only used by `POST /process`.** Dashboard runs execute in the RunPod handler (`runpod-test/handler.py`), which has its own implementation of each model and currently supports only `mean_pixel_v1` and `dark_light_v1`. A new plugin therefore appears in the dashboard's model list, but RunPod returns an "unsupported model_id" error for it until the handler supports it.

**Model submissions are never loaded as plugins.** Packages uploaded through `/submit_model` are stored in `model_submissions/` for review only. A new plugin reaches `Software/processing/` through a reviewed pull request.

Current plugins:

| File | `MODEL_ID` | Returns |
|---|---|---|
| `dark_light.py` | `dark_light_v1` | `classification`, `sigmoid_score`, `mean_val`, `units` |
| `mean_pixel.py` | `mean_pixel_v1` | `mean_pixel` |
| `malaria_cnn.py` | `malaria_cnn_v1` | `classification`, `confidence`, `p_infected`, `p_uninfected` (needs `torch`) |

A standard output format for `run()` is being introduced, based on the v0.1 report format (issues #37 and #40). Tests that check new classifiers against it will follow.

### Compatibility

Before a run, the server compares the case's metadata (in `meta.json`) with the plugin's `MODEL_TAGS`:

- **Required keys** (`domain`, `task`, `label_schema`, `preproc_profile`): if the model sets one (as `expects.<key>` or `<key>`), the case must have exactly that value.
- **Recommended keys** (`specimen`, `modality`, `stain`, `magnification`): if the model lists allowed values (as `compatible.<key>`), the case's value must be one of them. `"any"` allows everything.

A case missing a key the model asks for is treated as incompatible. Uploading with tags fills in defaults for missing keys (`domain: health`, `task: image_analysis`, `label_schema: none`, `preproc_profile: none`, `specimen: cell`, `modality: microscopy`, `stain: unknown`, `magnification: unknown`). `POST /compatibility` runs the same check without starting a run.

## Data model

| Table | Columns |
|---|---|
| `Case` | `id`, `case_id` (unique), `created_at`, `description` |
| `TestResult` | `id`, `case_id` → `Case.case_id`, `test_name`, `result`, `units`, `timestamp` |

The schema is created with `db.create_all()` at startup. This creates missing tables but never changes existing ones, so any schema change needs a migration for existing databases, including the live one. (`migrations/001_tags.sql` defines `datasets` and `models` tables that `app.py` doesn't use yet.)

## API routes

Routes marked **admin** are admin-only. If you need to use one, please reach out to a maintainer by [opening a GitHub issue](https://github.com/PubInv/librecorder/issues).

| Group | Route | Method | Access | Purpose |
|---|---|---|---|---|
| Pages | `/` | GET | public | Dashboard |
| | `/upload_image` | GET | public | Browser upload form |
| | `/register_tag` | GET | public | Tag registry page |
| | `/upload_model` | GET | public | Model submission form |
| | `/render/<case_id>` | GET | public | Case viewer page |
| | `/rich_results/<case_id>` | GET | public | Images with result overlays |
| | `/model_action/<job_id>` | GET | public | Progress page for a model run |
| | `/model_submission/<submission_id>` | GET | **admin** | Review page for one submission |
| Cases and files | `/upload` | POST | public | Upload one `.jpg`/`.jpeg`/`.png`/`.tif`/`.tiff`/`.txt` file (form field `file`, optional `case_id` and comma-separated `tags`) |
| | `/import_folder` | POST | **admin** | Copy images from a folder on the server's own machine into a case, new unless `case_id` is given (JSON `src`, optional `case_id`, `description`) |
| | `/cases` | GET | public | List cases |
| | `/cases/<case_id>` | GET | public | List files in a case |
| | `/cases/<case_id>/<filename>` | GET | public | Download a file (RunPod uses this to fetch images) |
| | `/meta/<case_id>` | GET, POST | GET public, POST **admin** | Read or save case metadata (`meta.json`) |
| | `/purge/<case_id>` | DELETE | **admin** | Delete a case, its files and its results |
| Tags | `/api/tags` | GET | public | List known tags |
| | `/api/tags` | POST | public | Add a tag (JSON `tag`) |
| Models and runs | `/models` | GET | public | List discovered plugins, with their tags |
| | `/compatibility` | POST | public | Check a case against a model (JSON `case_id`, `model_id`) |
| | `/start_model_run` | POST | public | Start a RunPod run on every image in a case (JSON `case_id`, `model_id`); at most 2 at once and 100 images per run |
| | `/job_status/<job_id>` | GET | public | Progress and per-image results of a run |
| | `/process` | POST | public | Run a plugin locally on one file (form `case_id`, `filename`, `processor` = plugin file name) |
| Results | `/record_result` | POST | **admin** | Store a result manually (JSON `case_id`, `test_name`, `result`, optional `units`) |
| | `/results/<case_id>` | GET | public | List stored results for a case |
| Studies | `/save_public_project` | POST | public | Save a study (JSON `title`, `question`, `case_id`, `models`, `runs`, …) |
| | `/public_projects` | GET | public | List saved studies |
| | `/public_projects/<project_id>` | GET | public | Get one saved study |
| Model submissions | `/submit_model` | POST | public | Submit a model package for review (form fields plus `files`) |
| | `/model_submissions` | GET | **admin** | List submissions (review queue) |

**Limits:** requests are capped at 50 MB, or 200 MB for `/submit_model`, and uploads, submissions and saved studies are refused when the server's free disk space is low. IDs in URLs and form fields can't contain `/`, `\` or control characters, or be `.` or `..`. These defaults can be changed with environment variables (see [Configuration](setup.md#configuration)).

## Current limitations

These are known gaps, listed so contributors know what to expect:

- **Shared admin access, no user accounts.** There's no record of which admin did what, and public routes still accept writes (uploads, tags, studies, submissions and capped model runs).
- **Dashboard runs depend on RunPod**, and the RunPod handler hardcodes its list of models (see [Classifier plugins](#classifier-plugins)). They can't run on a local computer.
- **Run state lives in memory.** Job progress and per-image results are lost when the server restarts, and the server must run as a single process for `/job_status` and the run limit to work.
- **Aggregation only understands two keys.** Runs average `mean_pixel` and count `classification`. Other keys appear in the per-image results but are not aggregated.
- **`/process` stores its result as a Python-style string** (not JSON) in `TestResult.result`, which is declared as 128 characters. SQLite ignores that limit, but other databases would not.
- **Plugins are re-imported on every request** to `/models`, `/compatibility` and `/start_model_run`.
- **Duplicate `MODEL_ID`s aren't detected.** The first file alphabetically wins.
- **`/rich_results` shows every stored result on every image**, because results aren't matched to images.
- **Schema changes need migrations** (see Data model).

## Repository layout

```
README.md, CONTRIBUTING.md, LICENSE
requirements.txt          web server dependencies
environment.yml           training environment for the malaria classifier
docs/setup.md             setup guide
docs/architecture.md      architecture overview (this page)
docs/research/            research guide and reports
runpod-test/              RunPod handler that runs dashboard model runs
Software/
  WebApp/                 Flask server, dashboard, database
    migrations/           SQL migrations
    uploads/              case files (created at runtime, never committed)
    model_submissions/    submitted model packages (created at runtime)
    public_projects/      saved studies (created at runtime)
  processing/             classifier plugins
  basic_classifier/       sample images and an early prototype
  malaria_classifier/     malaria model training and data
```

## Vision diagrams

These diagrams were previously in the main README.

The most recent architecture:

<img width="960" height="720" alt="Architecture #1 (1)" src="https://github.com/user-attachments/assets/69e6bbe8-6755-4211-b50c-f9f0e4918d16" />

An older, different view of the same thing:

![Librecorder](https://github.com/user-attachments/assets/6b981346-d832-4b1f-b75a-c0060d920960)

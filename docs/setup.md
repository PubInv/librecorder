# Setup guide

This guide gets the Librecorder web server running locally on your own computer. 

Setup instructions are the same for both code contributors and researchers.

## Prerequisites

Please ensure you have git and Python 3.12 or newer installed (tested with 3.12 and 3.14).

To check your version, open your terminal and run these commands: 
- `git --version`
- `python --version` for Windows, `python3 --version` for Mac/Linux. 

If needed, refer to the official [git](https://www.git-scm.com/downloads) and [Python](https://www.python.org/downloads/) installation docs. On Windows, tick **"Add python.exe to PATH"** in the Python installer.

## Setting up the server

### 1. Get the code

Download the code and move into the folder it creates.

```
git clone https://github.com/PubInv/librecorder.git
cd librecorder
```

### 2. Create an environment and install dependencies

Server dependencies are listed in [`requirements.txt`](../requirements.txt) in the repository root. The server also needs `requests`, which `requirements.txt` doesn't list yet, so install it too. Pick **one** of the options below.

#### Option A: venv (recommended)

Mac/Linux:
```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt requests
```

Windows (Command Prompt):
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt requests
```

In PowerShell, use `.venv\Scripts\Activate.ps1`. If you get a script execution error, use Command Prompt instead.

#### Option B: conda

```
conda create -y -n librecorder-web python=3.12
conda activate librecorder-web
pip install -r requirements.txt requests
```

> **Note:** `environment.yml` in the repository root is **not** the web server environment. It is a Windows/CUDA export of the training environment for `Software/malaria_classifier/`, and it is missing `flask-cors` and `flask-sqlalchemy`, so the server won't start from it.

#### Optional extras

| Package | Needed for |
|---|---|
| `torch` | The malaria classifier (`Software/processing/malaria_cnn.py`). Without it, that model simply does not appear in the model list. |
| tkinter | The desktop upload client `Software/WebApp/upload_pic.py`. Some Linux systems lack it (install with `sudo apt install python3-tk`). |

Install torch with `pip install torch`.

### 3. Run the server

```
cd Software/WebApp
python app.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) once you see `Running on http://127.0.0.1:8000`. You should see the Librecorder dashboard. Use `http://`, not `https://`. Press `Ctrl+C` to stop the server.

Some routes are admin-only (such as deleting a case). If you need to use one, please reach out to a maintainer by [opening a GitHub issue](https://github.com/PubInv/librecorder/issues).

**Warning:** the server listens on all network interfaces (`0.0.0.0`), and most routes have no login, so anyone on your network can use them. Only run it on networks you trust.

### 4. Check that it works

To check from the command line, leave the server running. Open a second terminal and `cd` back to the `librecorder` folder, then run:

```
# 1. List the available models
curl http://127.0.0.1:8000/models

# 2. Upload a sample image (creates a new case; prints its case_id and filename)
curl -F "file=@Software/basic_classifier/stomach_1.jpeg" http://127.0.0.1:8000/upload

# 3. Run a plugin on that image (replace <case_id> and <filename>)
curl -F "case_id=<case_id>" -F "filename=<filename>" -F "processor=dark_light" http://127.0.0.1:8000/process

# 4. Read the stored result
curl http://127.0.0.1:8000/results/<case_id>
```

The test case stays on your local server; deleting cases is admin-only (see [step 3](#3-run-the-server)).

Step 1 should list at least `dark_light_v1` and `mean_pixel_v1` (plus `malaria_cnn_v1` if torch is installed). In step 3, `processor` is the plugin's file name without `.py`, not its `MODEL_ID`. These commands work as written on Mac/Linux and in Windows Command Prompt.

> **Model runs from the dashboard don't work locally.** The dashboard's "run model" button sends each image to [RunPod](https://www.runpod.io/), a cloud GPU service, which needs RunPod credentials on the server and a public URL it can download the images from. Locally, the run finishes but every image fails with "RunPod secrets are not configured". Use `POST /process` (step 3) to run a plugin on your own machine instead. See [How model runs work](architecture.md#how-a-model-run-works).

## Things to know

- **Using the server changes tracked files.** Uploading or running models modifies the database `Software/WebApp/openlims.db`, and Python may modify or add `__pycache__/*.pyc` files. Do not commit those changes. Undo them with:
  ```
  git restore Software/WebApp/openlims.db Software/WebApp/__pycache__ Software/processing/__pycache__
  ```
  and delete any new, untracked `__pycache__` files that `git status` shows.
- **Uploads are stored on disk** in `Software/WebApp/uploads/<case_id>/`.
- **`upload_pic.py` still points at the old live server** (`microlab.parccommons.org`). Change `SERVER` at the top of the file to `https://librecorder.org` for the live site, or `http://127.0.0.1:8000` for your local one.

## Configuration

The server reads these optional environment variables at startup:

| Variable | Default | What it does |
|---|---|---|
| `LIBRECORDER_CORS_ORIGINS` | not set (CORS off) | Comma-separated list of other websites allowed to call the API from a browser. The dashboard doesn't need this. |
| `LIBRECORDER_MAX_UPLOAD_MB` | `50` | Largest request the server accepts. |
| `LIBRECORDER_MAX_SUBMISSION_MB` | `200` | Largest model submission (`/submit_model`). |
| `LIBRECORDER_MIN_FREE_MB` | `1024` | Uploads, submissions and saved studies are refused when free disk space drops below this. |
| `LIBRECORDER_MAX_CONCURRENT_RUNS` | `2` | Most dashboard model runs at once; more are refused until one finishes. |
| `LIBRECORDER_MAX_IMAGES_PER_RUN` | `100` | Most images in one dashboard model run. |

## Next steps
Now that you have the server running locally on your computer, you can begin contributing.
- See how the pieces fit together: [architecture.md](architecture.md)
- Start experimenting with your own model or data: [research guide](research/README.md)
- Review the rules for contributing code: [CONTRIBUTING.md](../CONTRIBUTING.md)

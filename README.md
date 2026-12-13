# Solar Power Monitoring APIs

Four REST API services for monitoring solar power plants, built with **Python** and **FastAPI**. They read plant data from the [ThingsBoard](https://thingsboard.io/) IoT platform, calculate expected power and energy losses, and write the results back so they can be shown on dashboards.

## How it fits together

```mermaid
flowchart LR
    PDF["PVsyst report (PDF)"] --> A["PDF to JSON"]
    A -->|plant settings| TB[("ThingsBoard")]
    TB -->|plant settings| B["Simple Forcast"]
    TB -->|plant settings| C["Solcast Forcast"]
    S["Solcast API"] -->|solar irradiance| C
    TB -->|alarms and sensor data| D["Loss Breakdown"]
    B -->|daily energy| TB
    C -->|5-minute power and daily energy| TB
    D -->|energy losses| TB
```

## The services

| Service | What it does |
|---|---|
| [PDF to JSON](PDF%20to%20JSON) | Reads a PVsyst simulation report and extracts the plant details (location, panels, inverters, losses) as JSON. It can save them directly to a ThingsBoard asset. |
| [Simple Forcast](Simple%20Forcast) | Calculates the daily energy a plant should produce under a clear sky, using a physics-based model (`pvlib`). |
| [Solcast Forcast](Solcast%20Forcast) | Calculates the expected power at 5-minute intervals, and the daily energy, from Solcast irradiance data (the sunlight reaching the panels). |
| [Loss Breakdown](Loss%20Breakdown) | Uses the previous day's alarms and sensor data to split lost energy into grid, inverter and other losses. |

The forecast and loss services work on a hierarchy of assets. They process each plant and then add the results up to the parent levels, such as a region or the whole portfolio.

## Technologies

- **API:** FastAPI, Uvicorn, Pydantic
- **Solar modelling and data:** pvlib, pandas, NumPy
- **PDF processing:** pdfplumber, PyMuPDF
- **Integrations:** ThingsBoard REST API, Solcast API

## Main endpoints

**PDF to JSON**

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/pdf/extract-direct` | Upload a PDF and get structured data back |
| POST | `/api/v1/pdf/fulltext-direct` | Upload a PDF and get all its text back |
| POST | `/api/v1/pdf/extract-direct-to-asset` | Extract the data and save it to a ThingsBoard asset |

**Simple Forcast and Solcast Forcast**

| Method | Path | Purpose |
|---|---|---|
| POST | `/forecast/start` | Start a background job for an asset and everything below it |
| POST | `/forecast/start-date` | The same for one chosen date (Solcast Forcast only) |
| GET | `/forecast/status/{job_id}` | Check the progress of a job |
| POST | `/forecast/new-asset` | Process a single new asset |

**Loss Breakdown**

| Method | Path | Purpose |
|---|---|---|
| POST | `/run/main-asset/{main_asset_id}` | Calculate the losses for an asset and everything below it |

Every service has interactive documentation at `/docs` when it is running.

## Run it locally

You need **Python 3.11 or 3.12** and a ThingsBoard account. Solcast Forcast also needs a Solcast API key. (The two forecast services do not install on Python 3.13, because of the `pydantic` version they use.)

Each service runs on its own. This example starts Solcast Forcast in PowerShell:

```powershell
git clone https://github.com/TNKodi/GP_ALL_Services.git
cd "GP_ALL_Services\Solcast Forcast"

py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.template .env    # then fill in your own values
python start_api.py
```

Then open http://localhost:8000/docs.

| Service | Settings file to copy to `.env` | Start command |
|---|---|---|
| PDF to JSON | `.env.example` | `python run.py` |
| Simple Forcast | `.env.template` | `python start_api.py` |
| Solcast Forcast | `.env.template` | `python start_api.py` |
| Loss Breakdown | `.env.example` | `python api.py` |

All four use port 8000 by default, so run one at a time or change the port.

> Passwords and API keys belong only in `.env`, which is ignored by git.

## More documentation

- PDF to JSON: [README](PDF%20to%20JSON/README.md), [quick start](PDF%20to%20JSON/docs/QUICKSTART.md), [example requests](PDF%20to%20JSON/docs/CURL_EXAMPLES.md)
- Simple Forcast: [README](Simple%20Forcast/README.md), [architecture](Simple%20Forcast/docs/ARCHITECTURE.md), [error handling](Simple%20Forcast/docs/ERROR_HANDLING.md)
- Solcast Forcast: [README](Solcast%20Forcast/README.md), [architecture](Solcast%20Forcast/docs/ARCHITECTURE.md), [error handling](Solcast%20Forcast/docs/ERROR_HANDLING.md)

## Author

Thisuka Kodithuwakku, [github.com/TNKodi](https://github.com/TNKodi)

Licensed under the [MIT License](LICENSE).

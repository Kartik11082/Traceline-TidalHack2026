# Traceline: pipeline anomaly alignment and growth tracking
A web app that lines up corrosion anomalies across pipeline in-line inspection (ILI) runs from different years, measures how much each one grew, and flags pipe segments at higher risk.

**Context:** TidalHack 2026 · **Stack:** Python, FastAPI, pandas, scikit-learn, AWS Lambda (container images), API Gateway, AWS SAM, React, Vite, Tailwind CSS, Framer Motion

## Summary
- Each ILI run reports anomalies by log distance and clock position, but odometer drift between runs means the same defect shows up at a different footage each time. Growth can only be measured after each defect is paired with its earlier reading.
- Take two inspection files, match the anomalies that are the same defect, compute growth rates, and point out where to inspect next.
- Built three FastAPI services packaged as Lambda container images, two of them deployed behind one API Gateway HTTP API. The matching service aligns runs on girth welds, matches anomalies with distance, clock and size tolerances, and scores risk with a Random Forest model. A converter service normalizes vendor files to one schema and serves a depth-growth model. A React front end handles upload, a pipe view, an anomaly list and statistics.
- Won 1st place at TidalHack @ TAMU 2026. Delivered a SAM stack (`tidalBackend`, stage `prod`) with `/health`, `/match`, `/predict`, `/convert` and `/predict/growth` routes, and a React front end built for S3 static hosting that calls them.

## How it works
- **Alignment.** Girth welds with the same joint number in both runs give distance offsets. A piecewise-linear correction maps old-run footage onto the new run.
- **Matching.** For each anomaly in the newer run, candidates must be within 2.0 ft (corrected), 1.5 clock hours and a compatible feature type. Similarity is 0.4 distance + 0.3 clock + 0.3 length/width. Results are MATCHED, UNCERTAIN, NEW or MISSING.
- **Growth and flags.** Depth growth is converted to % per year, and the service flags new, missing and uncertain matches, rapid (>3%/yr) or negative growth, and length mismatches. Depth sets the severity level.
- **Risk prediction.** `/predict` splits the pipe into 100 ft segments, builds per-segment features (anomaly count, max depth, weld distance) and scores them with a Random Forest regressor trained on the 2007->2015 and 2015->2022 run pairs.
- **Conversion and trends.** `/convert` reads CSV or Excel, maps column-name variants to one schema, and returns CSV or dashboard JSON. `/predict/growth` takes a footage range and returns predicted depth per inspection year with year-to-year growth rates from a gradient boosting model.

```
ILI CSV/XLSX -> /convert -> /match (weld alignment -> anomaly matching -> growth) -> React dashboard
                             /predict (100 ft segments -> Random Forest risk)    -> statistics page
```

## Layout
```
Backend/
  infra/sam/template.yaml, samconfig.toml   HTTP API and two Lambda functions
  services/anomaly-matching-api/            /match, /predict; model in assets/models/corrosion_risk_model.pkl
    fixtures/scripts/                       data cleaning, matching and model training scripts
  services/file-converter-api/              /convert, /predict/growth; growth model + metadata in assets/
  services/matching-growth-api/             standalone matching and growth service (not in the SAM stack)
Frontend/
  src/pages/                                Home, Upload, Dashboard, Statistics
  src/components/                           pipe and cross-section views, anomaly list, filters
  src/services/api.js                       backend URLs
  website.json                              S3 static website config
```

## Run it
Backend with SAM (needs Docker running and AWS credentials for deploy), from `Backend/`:
```bash
sam build -t infra/sam/template.yaml
sam local start-api -t .aws-sam/build/template.yaml    # http://127.0.0.1:3000
sam deploy --guided -t .aws-sam/build/template.yaml
```
Or run one service directly:
```bash
cd Backend/services/anomaly-matching-api      # file-converter-api on 8001, matching-growth-api on 8002
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000    # MODEL_PATH overrides the model file
```

Frontend (set the four API URLs at the top of `src/services/api.js` to your deployment first):
```bash
cd Frontend
npm install
npm run dev        # http://localhost:5173
```

# NEXORAA — AI Data Analyst

Upload a dataset and get clear answers from it: statistical summaries,
visualizations, AI-generated insights, and a chat box where you ask
questions about your data in plain English.

## Features

- **Upload CSV or XLSX** — drag & drop or browse; a built-in demo
  dataset is included if you just want to try it.
- **Dataset overview** — rows, columns, missing values, duplicates,
  column types and a data-quality check.
- **Statistics** — numerical summary (count, mean, median, min, max,
  standard deviation) and categorical summary (unique values, top value).
- **Visualizations** — charts generated from your columns.
- **AI insights** — generated with Google Gemini when an API key is
  configured, with a built-in fallback summary when it is not.
- **Ask NEXORAA** — plain-English questions about the uploaded dataset.
- **Report** — executive summary, data-quality overview and key insights,
  printable / savable as PDF from the browser.

## Tech stack

- **Backend:** Python + FastAPI (`api/index.py`), pandas + NumPy for
  analysis, openpyxl for XLSX files, google-genai for AI insights.
- **Frontend:** plain HTML, CSS and JavaScript (`public/`) — no build step.
- **Hosting:** Vercel (`vercel.json` routes `/api/*` to the FastAPI app
  and everything else to the static frontend).

## Run locally

```bash
git clone https://github.com/Tirthkapatel/nexoraa.git
cd nexoraa
pip install -r requirements.txt
cd api && python index.py   # serves on http://127.0.0.1:8000
```

## Configuration

Copy `.env.example` to `.env` and set your key (optional — without a key
the app still analyses data and shows fallback insights):

```
GEMINI_API_KEY=your-key-here
```

Extra keys can be added as `GEMINI_API_KEY_2`, `GEMINI_API_KEY_3`, … and
are tried in turn if one fails. Never commit a real `.env` file.

## Project structure

```
api/
  index.py            FastAPI app: upload, analysis, insights, ask
  requirements.txt    Backend dependencies (used by Vercel)
public/
  index.html          Dashboard page
  style.css           Styles
  app.js              Upload flow, charts, chat, report
  demo_dataset.csv    Sample data for the demo button
vercel.json           Routing for Vercel deployment
```

## License

[MIT](LICENSE) © Tirth Kapatel

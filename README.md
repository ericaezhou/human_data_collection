# Financial Filing Q&A: Worker Platform Mock-up

A clickable mock-up of the worker-facing data collection platform, with a built-in guided walkthrough.

## Run it
Open `index.html` in a browser, or serve the folder locally (`python3 -m http.server`) and open `http://127.0.0.1:8000`.

- **Walkthrough** (top right) starts the step-by-step tour. Use ← / → to navigate, and Esc to exit.
- Add `#tour` to the URL to start the tour automatically.
- After a submission passes all checks and is confirmed, **Download JSON** saves it as `<submission_id>.json` in the project's data schema. The review dialog also has a **Copy** button for the same JSON. `cik` is parsed from the SEC URL; `filing_type` and `industry` come from mock backend lookups: `COMPANIES` (the 46 companies suggested in Collection progress) and `FILING_FORMS` (an SEC EDGAR snapshot of their 10-K/10-Q filings since Oct 1, 2023). Filings not in the snapshot fall back to the period-end date in the URL file name. `pdf` is a placeholder storage link.

## Structure
- `index.html`: the page (HTML, CSS, and JS in one file)
- `assets/surge-logo.png`: header logo

Per-category industry targets (`INDUSTRIES[].cells`), the `SHOW_PERCENT` toggle, and past submissions per company + form type (`FILING_COUNTS`, with the `FILING_WARN_AT` notice and `FILING_CAP` limit; `FILING_FORMS` stands in for the backend form-type lookup) are defined in the `CONFIG / MOCK DATA` block at the top of the script. Walkthrough copy and sample answers are in `SAMPLE` and `TOUR`.

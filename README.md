# Nigeria H-1B Tracker

News tracker for H-1B visas for Nigerians, the US travel ban (Proclamation 10998) and the Lagos/Abuja consulates.

- Page: `index.html` (GitHub Pages from `main`).
- `.github/workflows/update-news.yml` runs every 15 minutes, pulls RSS feeds with `.github/scripts/fetch_news.py` and writes `feed.json` to the `news-data` branch.
- Hand-curated sections load from `curated.json` on the `news-data` branch.

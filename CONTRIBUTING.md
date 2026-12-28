# Contributing to GitCrawlee

## Setup
1. Fork the repo and clone your fork.
2. Backend (needs Google Chrome installed, Selenium drives it):
   ```bash
   python -m venv env
   env\Scripts\activate            # Windows
   source env/bin/activate         # macOS / Linux
   pip install -r requirements.txt
   python run.py                   # API on http://127.0.0.1:5000
   ```
3. Frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

You can test any endpoint without the frontend: open http://127.0.0.1:5000/docs and use "Try it out", or open a URL like http://127.0.0.1:5000/issues/fastapi/fastapi.

## Workflow
- One issue = one branch = one pull request. Name the branch after the issue, e.g. `fix/comma-numbers`.
- Write `Fixes #<issue number>` in the PR description so the issue closes on merge.
- In the PR, paste the endpoint's output before and after your fix.
- Keep changes small and on topic. Don't reformat or rewrite code the issue doesn't touch.
- Don't commit `env/`, `node_modules/` or `__pycache__/`.
- Questions about an issue go in that issue's comments.

## Code style
- Keep every response's shape the same: same field names, same types. The frontend and `backend/schemas.py` depend on them.
- Use short comments that say WHY, not docstrings. Selectors break when GitHub changes its markup, so the comment should say what on the page you are matching.

  Do:
  ```python
  # Stars are plain text next to the star icon, not a link to /stargazers
  star_icon = item.select_one('svg[aria-label="star"]')
  ```

  Don't:
  ```python
  def get_stars(item):
      """
      This function extracts the number of stars from the repository item.
      Args: item: the BeautifulSoup element ...
      Returns: float: the number of stars
      """
  ```

- Prefer selectors that are unlikely to change (aria-labels, hrefs, `itemprop`, ids, embedded JSON) over class names with random endings like `languageList__0mbjU5`. Those change whenever GitHub redeploys.
- Reuse the helpers in `crawlers/utils.py` (`parse_number`, `safe_get_text`, `first_by_selectors`) instead of writing new ones.

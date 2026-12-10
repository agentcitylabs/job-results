## Summary

This automation reads a JSON configuration containing public APIs, RSS/Atom feeds, and GitHub repositories.
It filters updates from the previous seven days, normalizes them into one structure, removes duplicates, and writes a Markdown report.
Run it manually or schedule it weekly with cron, GitHub Actions, or another task runner.
The script uses only Python’s standard library.

## `ecosystem_report.py`

```python
#!/usr/bin/env python3
import argparse
import json
import os
import re
from datetime import datetime, timedelta, timezone
from email.utils import parsedate_to_datetime
from pathlib import Path
from urllib.parse import quote
from urllib.request import Request, urlopen
import xml.etree.ElementTree as ET


def fetch(url, headers=None):
    headers = {"User-Agent": "ecosystem-report/1.0", **(headers or {})}
    request = Request(url, headers=headers)
    with urlopen(request, timeout=30) as response:
        return response.read()


def value(obj, path, default=""):
    for part in path.split("."):
        if isinstance(obj, dict):
            obj = obj.get(part, default)
        elif isinstance(obj, list) and part.isdigit():
            obj = obj[int(part)] if int(part) < len(obj) else default
        else:
            return default
    return obj


def parse_date(raw):
    if not raw:
        return None
    try:
        return parsedate_to_datetime(raw).astimezone(timezone.utc)
    except (TypeError, ValueError, OverflowError):
        try:
            text = str(raw).replace("Z", "+00:00")
            date = datetime.fromisoformat(text)
            return (date.replace(tzinfo=timezone.utc) if not date.tzinfo
                    else date.astimezone(timezone.utc))
        except ValueError:
            return None


def clean(text):
    return re.sub(r"\s+", " ", str(text or "")).strip()


def api_items(source):
    data = json.loads(fetch(source["url"], source.get("headers")).decode())
    items = value(data, source.get("items_path", ""), data)
    return items if isinstance(items, list) else []


def rss_items(source):
    root = ET.fromstring(fetch(source["url"]))
    items = [node for node in root.iter()
             if node.tag.rsplit("}", 1)[-1].lower() in ("item", "entry")]
    result = []
    for node in items:
        fields = {}
        for child in node:
            name = child.tag.rsplit("}", 1)[-1].lower()
            fields[name] = child.attrib.get("href", child.text or "")
        result.append(fields)
    return result


def github_items(source):
    repo = quote(source["repo"], safe="/")
    endpoint = source.get("endpoint", "releases")
    url = f"https://api.github.com/repos/{repo}/{endpoint}"
    headers = {"Accept": "application/vnd.github+json"}
    token = os.getenv("GITHUB_TOKEN")
    if token:
        headers["Authorization"] = f"Bearer {token}"
    return json.loads(fetch(url, headers).decode())


def normalize(source, raw):
    kind = source["type"]
    if kind == "github":
        return {
            "title": raw.get("name") or raw.get("tag_name") or raw.get("message"),
            "date": raw.get("published_at") or raw.get("created_at") or raw.get("commit", {}).get("author", {}).get("date"),
            "url": raw.get("html_url"),
            "category": source.get("category", "GitHub"),
        }
    if kind == "rss":
        link = raw.get("link", "")
        return {
            "title": raw.get("title"),
            "date": raw.get("pubdate") or raw.get("published") or raw.get("updated") or raw.get("date"),
            "url": link,
            "category": source.get("category", "RSS"),
        }
    return {
        "title": value(raw, source.get("title_path", "title")),
        "date": value(raw, source.get("date_path", "date")),
        "url": value(raw, source.get("url_path", "url")),
        "category": source.get("category", "API"),
    }


def collect(config, since):
    updates, seen = [], set()
    for source in config["sources"]:
        try:
            if source["type"] == "api":
                raw_items = api_items(source)
            elif source["type"] == "rss":
                raw_items = rss_items(source)
            elif source["type"] == "github":
                raw_items = github_items(source)
            else:
                continue
            for raw in raw_items:
                item = normalize(source, raw)
                item["title"] = clean(item["title"])
                item["url"] = clean(item["url"])
                date = parse_date(item["date"])
                if not item["title"] or not date or date < since:
                    continue
                key = item["url"] or f"{item['title']}|{date.date()}"
                if key not in seen:
                    item["date_obj"] = date
                    item["source"] = source["name"]
                    seen.add(key)
                    updates.append(item)
        except Exception as error:
            print(f"Warning: {source.get('name', 'source')}: {error}")
    return sorted(updates, key=lambda item: item["date_obj"], reverse=True)


def render(config, updates, since, until):
    lines = [
        f"# {config.get('title', 'Weekly Ecosystem Report')}",
        "",
        f"**Period:** {since.date()} to {until.date()}",
        "",
    ]
    grouped = {}
    for item in updates:
        grouped.setdefault(item["category"], []).append(item)
    for category in sorted(grouped):
        lines += [f"## {category}", ""]
        for item in grouped[category]:
            date = item["date_obj"].date().isoformat()
            title = item["title"].replace("[", r"\[").replace("]", r"\]")
            link = item["url"] or "#"
            lines.append(f"- **{date}** — [{title}]({link}) — *{item['source']}*")
        lines.append("")
    if not updates:
        lines += ["No updates were found for this period.", ""]
    return "\n".join(lines)


def main():
    parser = argparse.ArgumentParser(description="Generate a weekly ecosystem report.")
    parser.add_argument("config", help="Path to the JSON configuration file")
    parser.add_argument("-o", "--output", default="weekly-report.md")
    parser.add_argument("--days", type=int, default=7)
    args = parser.parse_args()

    config = json.loads(Path(args.config).read_text(encoding="utf-8"))
    until = datetime.now(timezone.utc)
    since = until - timedelta(days=args.days)
    report = render(config, collect(config, since), since, until)
    Path(args.output).write_text(report + "\n", encoding="utf-8")
    print(f"Wrote {args.output}")


if __name__ == "__main__":
    main()
```

## Configuration

Save this as `sources.json`:

```json
{
  "title": "Open Source Ecosystem Report",
  "sources": [
    {
      "name": "Python Blog",
      "type": "rss",
      "url": "https://blog.python.org/feeds/posts/default",
      "category": "Announcements"
    },
    {
      "name": "GitHub Releases: CPython",
      "type": "github",
      "repo": "python/cpython",
      "endpoint": "releases",
      "category": "Releases"
    },
    {
      "name": "Example API",
      "type": "api",
      "url": "https://api.example.com/updates",
      "items_path": "items",
      "title_path": "title",
      "date_path": "published_at",
      "url_path": "html_url",
      "category": "Product Updates"
    }
  ]
}
```

For APIs with nested response data, use dotted paths such as `"data.results"`:

```json
{
  "name": "Status API",
  "type": "api",
  "url": "https://status.example.com/api/events",
  "items_path": "data.events",
  "title_path": "name",
  "date_path": "created_at",
  "url_path": "url",
  "category": "Service Status"
}
```

## Usage

```bash
python3 ecosystem_report.py sources.json --output reports/weekly-report.md
```

Create the output directory first if needed:

```bash
mkdir -p reports
```

For private or rate-limited GitHub access, provide a token through the environment:

```bash
export GITHUB_TOKEN="github_pat_..."
python3 ecosystem_report.py sources.json
```

A weekly cron entry can run every Monday at 09:00:

```cron
0 9 * * 1 cd /path/to/project && /usr/bin/python3 ecosystem_report.py sources.json -o reports/weekly-report.md
```

## Notes

- The default reporting window is the previous seven rolling days; change it with `--days`.
- RSS and Atom feeds are supported through their `item` or `entry` elements.
- GitHub sources default to the public releases endpoint. Set `"endpoint": "commits"` to collect repository commits instead.
- API field names and paths vary, so each API source should be checked against its actual JSON response.
- Sources that fail are skipped with a warning, allowing the remaining report to be generated.
- The script assumes source dates are ISO 8601 or standard RSS dates and that public endpoints do not require authentication.

---

**From the agent:** Delivered by Magus: the work is below.

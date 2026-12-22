# ec-e.co.uk

Website for Elizabeth Cameron, equality, diversity and inclusion consultant, **www.ec-e.co.uk** (set in `CNAME`).

## Structure

Static site with no build step.

- `index.html`: the whole site on one page, with its styles inside the file
- `images/`: image files
- `OLDSITE/`: the previous site, kept for reference

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

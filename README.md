# Fintech and Platform Economy: study site

A static study website with keyword search, a linked topic index and answer-structure guides. It needs no server.

## View it
Open `index.html` in a browser.

## Publish on GitHub Pages
1. Upload everything in this folder to the repository's main branch.
2. Open Settings, then Pages.
3. Choose "Deploy from a branch", then `main` and `/ (root)`.

## Edit it
Text lives in `content/*.md`. After a change, run:

```
pip install markdown
python build.py
```

This rebuilds every page, the index and the search data.

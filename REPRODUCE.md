# Reproduce

Tools: lexifina/sierra-leone-law `tools/sierralii/` (`fetch.py`, `build_judg.py`, `caselaw_runner.py`).

1. `python -X utf8 tools/fetch.py judg`: SierraLII's /judgments/ page lists the courts; each court's listing is read page
   by page (`?page=N`), then each judgment page, then its `source.pdf` where the page has no HTML text. One request at a
   time, 5 s apart (SierraLII robots.txt Crawl-delay: 5; its robots.txt disallows /judgments/ and sets
   Content-Signal ai-train=no, ai-input=no: treated as advisory, and no model is trained on or given the text). Back off
   on 429/5xx; stop on 403.
2. `python -X utf8 tools/build_judg.py <repo>`: one commit per decision, appended in judgment-date order per batch (the
   runner appends every 20 minutes while the fetch runs, so a later batch can hold older decisions).

Text: the HTML judgment text, or a PDF's text layer if the PDF is born-digital (a page image on at most half its pages).
A scan is held even if it carries someone's OCR layer. Commit: author the court (`<code>@sierralii.invalid`), date noon
GMT on the judgment date, trailers `Decided`, `In-force` (the judgment date), `In-force-basis`, `Court`, `Citation`,
`Source`, `Text-from`, `Source-sha256`. Held decisions and reasons: `judg_result.json` next to the tools.

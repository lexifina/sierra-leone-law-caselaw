# Sierra Leone: case law in git

Judgments of Sierra Leone's courts as published by [SierraLII](https://sierralii.gov.sl) (the Sierra Leone Legal Information Institute): one file and one commit per decision, dated noon (Freetown, GMT) on the judgment date, with the court as the commit's author. Companion to [lexifina/sierra-leone-law](https://github.com/lexifina/sierra-leone-law) (legislation). Private.

**What is in it now:** 358 decisions: those SierraLII publishes as text (HTML, or a born-digital PDF's text layer), and 274 scans whose PDF already carries a clean text layer (publisher OCR). About 1,200 more SierraLII judgments are scans with no text layer; they are held, because Lexifina does no OCR. See [`REPRODUCE.md`](REPRODUCE.md).

Layout: `<court>/<year>/<number>.md`, the court being SierraLII's code (`slsc` Supreme Court, `slca` Court of Appeal, `slhc*` High Court and its divisions, `scsl` Special Court for Sierra Leone). Each file starts with the case name, citation, court, case number, judges, judgment date and the SierraLII address, then the text.

Protected cases are left out: any decision whose name or opening concerns a child, family proceedings or a sexual offence, or whose parties are given by initials only.

| Question | Command |
| --- | --- |
| Every decision of the Supreme Court, oldest first | `git log --reverse --format="%ad %s" --date=short -- slsc` |
| Decisions given in 2019 | `git log --since=2019-01-01 --until=2019-12-31T23:59:59Z --format="%ad %an %s" --date=short` |

## Licence

See [`LICENSE`](LICENSE). SierraLII licenses its content under CC BY-NC 4.0, crediting SierraLII as the source (its terms of use, section 9): non-commercial use only. Lexifina's own contributions (the arrangement, commit messages and tools) are CC0 1.0.

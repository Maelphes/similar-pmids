<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="Similar PMIDs logo" width="120">
  </picture>
</p>

# Similar PMIDs

**Get the PubMed "Similar articles" of your seed PMIDs, in your browser.**

Paste the PMIDs of one or more seed articles and get back the PMIDs of the articles that PubMed lists as *similar* to them: the same list you see under "Similar articles" on a PubMed abstract page, but for many seeds at once and as a clean, downloadable list. The whole tool is a single HTML file that runs in your browser. There is nothing to install and no server involved.

It is a sibling of [UID Swap](https://github.com/Maelphes/uid-swap) and shares its look, feel and request etiquette. Use UID Swap first if your seeds are DOIs or PMCIDs.

**Use it now:** <https://maelphes.github.io/similar-pmids/> (after enabling GitHub Pages, see [Publishing](#publishing-on-github-pages))

## What it is for

* Expanding a set of known relevant articles ("seed papers") into candidate records, for example when developing a systematic review search strategy or checking its recall.
* Finding which articles PubMed considers close to *several* seeds at once (set "Similar to at least … seeds" to 2 or more).
* Getting the PMIDs as a plain list, a CSV, or a ready-to-paste PubMed query.

## How to use it

1. **Open the page** or open `index.html` in any modern browser.
2. **Enter seed PMIDs**: paste them or click *Load file…*. Accepted: a line with only digits (5 to 9 digits; several may share a line, separated by commas, semicolons, spaces or `OR`, so a list like `20094120 OR 37024227 OR 39116860` works), `PMID: 34082712`, a tagged number such as `34082712[uid]` or `34082712[pmid]` (so the output of *Copy as PubMed query* can be pasted back in), or a PubMed link such as `https://pubmed.ncbi.nlm.nih.gov/34082712/`. DOIs and PMCIDs are not seeds; the page tells you how many it ignored.
3. **Choose options:**
   * *Similar articles per seed*: top 5, 10, 20, 50, or all that PubMed returns (usually 100 to a few hundred).
   * *Similar to at least … seeds*: keep only articles found for at least this many seeds.
   * Optional email (recommended) and NCBI API key, see [Being a good API citizen](#being-a-good-api-citizen).
4. Click **Find similar articles**. The expected number of requests is shown before you start; *Cancel* stops at any time.
5. **Use the results:**
   * The main table lists each similar article once, with the number of seeds it is similar to, its best rank among them (1 = most similar), and which seeds. Default order: most seeds first, then best rank. Tick *Sort by PMID* for numeric order.
   * *Leave out the seeds themselves* removes seeds that are also similar to another seed.
   * *Copy PMID list* / *Download PMID list (.txt)*: one PMID per line.
   * *Copy as PubMed query*: `123[uid] OR 456[uid] OR …`, for pasting into PubMed (very long lists may exceed what the web form accepts).
   * *Download table (.csv)*: `pmid,n_seeds,best_rank,seeds`.
   * *Download per seed (.csv)*: `seed_pmid,rank,similar_pmid,score`, one row per seed/similar pair, so you can see exactly where each result came from.
   * The *Seeds* table shows the status of each seed.

Changing the options after a run re-computes the result from what was already fetched; it sends no new requests.

### What the statuses mean

| Status | Meaning |
|---|---|
| found | NCBI returned similar articles for this seed. |
| no similar articles returned | The PMID is not in PubMed, or PubMed has not computed neighbours for it (for example very new or very short records). The tool cannot tell these apart. |
| error | The request kept failing (network problem, service overloaded). This does **not** mean there are no similar articles. Use *Retry failed*. |
| skipped | You cancelled before this seed was processed. |

## How it works, in simple terms

PubMed computes similar articles with a word-weighting model over titles, abstracts and MeSH terms ([PubMed help](https://pubmed.ncbi.nlm.nih.gov/help/#computation-of-similar-articles)). NCBI exposes the result through the E-utilities `elink` service as the link set `pubmed_pubmed`. The page calls

```
elink.fcgi?dbfrom=pubmed&db=pubmed&cmd=neighbor_score&linkname=pubmed_pubmed&id=<seed>&id=<seed>&…
```

Repeating `id=` returns one result set per seed (a comma-separated list would merge all seeds into one). Each result is a ranked list of PMIDs with a similarity score. The page then combines the lists, counts for how many seeds each PMID appears, and applies your options. Everything lives in `index.html`; the lookup logic is kept separate from the page-drawing code so it can be tested on its own.

Notes:

* Scores are relative to one seed and not comparable between seeds. The tool therefore ranks by position (rank), not by score; scores are only in the per-seed CSV.
* The list is a snapshot of what PubMed returns today. PubMed recomputes neighbours as it grows, so results change over time.

## Being a good API citizen

* Seeds are de-duplicated and sent in **batches** of up to 40 per request (POST).
* Requests are sent **one at a time** with a pause between them (about 400 ms, or 150 ms with an API key). NCBI's published limit is 3 requests per second, or 10 with an API key.
* Temporary errors (HTTP 429 and 5xx, or NCBI's "rate limit exceeded" message) are **retried with increasing waits** and honour `Retry-After`. After five failed attempts the seeds are marked *error*, never silently treated as "no similar articles".
* Results are **cached for the browser session**.
* Requests identify the tool with `tool=similar-pmids`. If you enter your **email address**, it is sent to NCBI (`email`) so they can contact you instead of blocking you. It is **not stored** unless you tick *Remember*.
* An **NCBI API key** is optional and free; the tool stays well below either limit.
* NCBI asks that very large jobs be run on weekends or between 21:00 and 05:00 US Eastern time.

## Privacy

* PMIDs are sent only to NCBI, directly from your browser.
* There are no analytics, trackers or third-party scripts.
* Your email and API key are sent to NCBI with your requests. They are saved in your browser only if you tick *Remember…*.
* "Remember" stores them **unencrypted** in the browser's `localStorage`. That storage is shared by every page under the same address (`maelphes.github.io`), so do not tick it on a shared computer or browser profile. The API key only affects NCBI's rate limit and can be revoked and recreated in your NCBI account.
* Your seed PMIDs show what you are working on. They are sent to NCBI, which sees them together with your IP address. Do not use the tool with seed lists that must stay confidential.
* GitHub Pages, which hosts the page, may log visits (including IP addresses), as any web host does.

## Security

* The page is one HTML file with no third-party scripts, libraries or fonts.
* A Content Security Policy (a `<meta>` tag at the top of the file) allows the page to connect only to `eutils.ncbi.nlm.nih.gov`. Code that got into the page by mistake or attack could therefore not send your input, email or key to another server. Inline scripts are allowed because the tool is a single file, so the policy limits where data can go; it does not prevent injected code from running.
* In the CSV downloads, a cell that starts with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet program shows it as text instead of running it as a formula.
* Protect your GitHub account with two-factor authentication if you host your own copy: the code on the page is the only thing that handles your key.

## Limitations

* The lists are computed suggestions, not a validated or complete search. PubMed recomputes them over time, so use them to complement a systematic search and document the date.
* Only PubMed's own similarity (`pubmed_pubmed`) is used. Other link sets (cited by, references, "also viewed") are not included.
* PMIDs alone on a line must have 5 to 9 digits; shorter ones need a label (`PMID: 123`) or a tag (`123[uid]`), to avoid mistaking years and page numbers for PMIDs.
* The tool needs an internet connection and a browser that allows requests to NCBI (all current mainstream browsers do).

## Running it locally

Download `index.html` and open it in a browser, or run `python3 -m http.server 8000` in the folder and open `http://localhost:8000`.

## Publishing on GitHub Pages

Push the repository, then under *Settings → Pages* choose *Deploy from a branch*, branch `master`, folder `/ (root)`.

## Disclaimer

Similar PMIDs is an independent tool. It is **not** an NLM or NCBI tool and is not affiliated with, sponsored by or endorsed by the U.S. National Library of Medicine (NLM) or the National Center for Biotechnology Information (NCBI). It only makes use of NCBI's public E-utilities API. "PubMed" is a service of the NLM; the PMIDs and similarity rankings it returns come from NCBI and are provided as is, without any guarantee.

## Data source and terms of use

* [NCBI E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25497/) (see their usage guidelines on that page)

## Credits

The sun and moon icons of the theme toggle are based on icons from [Lucide](https://github.com/lucide-icons/lucide) (ISC licence) and [Feather](https://github.com/feathericons/feather) (MIT licence); see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). The Similar PMIDs logo is original work.

## License

Released under the [MIT License](LICENSE).

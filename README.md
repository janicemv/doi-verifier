# DOI Verifier: Funding and Open Access Checker

Give it a list of articles and it tells you, for each one, whether its funding is mentioned and whether it is open access. It is a single HTML page with no installation and no server.

**Use it here:** https://janicemv.github.io/doi-verifier/

## How to use

1. **Add your list.** Upload an Excel or CSV file, or paste it from Excel with the header row. The app looks for a `PID` or `DOI` column, which can hold plain DOIs or full URLs. If a DOI is missing, it searches by title.
2. **Enter what to look for:** award numbers, programme names or project names, one per line. If each article has its own, pick the matching column from your list.
3. **Enter your email** (required by Unpaywall) and click **Check articles**.
4. **Review the table** and download it as Excel or CSV. Your original columns are kept.

## Reading the results

| Result | Meaning |
|---|---|
| **Found** | At least one term (award, programme or project) appeared. The table shows where. |
| **Not found** | No term appeared in the public records. If the notes say "Metadata only", check the PDF. |
| **Not verified** | The DOI could not be identified, or a database did not respond. You can retry. |

## Data sources

All sources are public and free.

| Source | Used for |
|---|---|
| [Unpaywall](https://unpaywall.org) | Open access status (main source) |
| [Crossref](https://www.crossref.org) | DOI search by title, funders and award numbers |
| [OpenAlex](https://openalex.org) | Funders and awards, open access fallback |
| [Europe PMC](https://europepmc.org) | Grants, PubMed IDs and open access full text (reference lists are ignored) |
| [DataCite](https://datacite.org) | DOIs not registered with Crossref, such as Zenodo and arXiv |
| [OpenAIRE](https://graph.openaire.eu) | Links to EU projects, when nothing was found elsewhere |

## Privacy

- Your file is read in your browser and is not uploaded. Funding terms are never sent anywhere.
- Article identifiers are sent to the databases above. Without an identifier, the title or citation is sent to Crossref, so do not include confidential or unpublished titles.
- Your email is sent only to Unpaywall and Crossref. The optional OpenAlex key is sent only to OpenAlex. Both are remembered only in your browser.
- There are no analytics or cookies.

## Limitations

- Results depend on what publishers register. Funding may be acknowledged in an article without appearing in these databases.
- Short acronyms can match unrelated text, so check the highlighted excerpt.
- Open access means a free version exists. It does not by itself show compliance with a funder's policy.
- Databases limit request rates, so long lists take a while.

Use the results as a first screening, not as formal proof of compliance. This is an independent tool, not affiliated with any of these services or any funder.

## Publishing your own copy

Fork the repository, then in **Settings → Pages** choose **Deploy from a branch**, `main`, `/ (root)`.

# DOI Verifier: Funding and Open Access Checker

Give it a list of articles and it tells you, for each one, whether its funding is mentioned, whether it is open access, whether it is deposited in a trusted repository, and which other MSCA grants it acknowledges. It is a single HTML page with no installation and no server.

**Use it here:** https://janicemv.github.io/doi-verifier/

## How to use

1. **Add your list.** Upload an Excel or CSV file, or paste it from Excel with the header row. The app looks for a `PID` or `DOI` column, which can hold plain DOIs or full URLs. If a DOI is missing, it searches by title.
2. **Enter what to look for:** award numbers, programme names or project names, one per line. If each article has its own, pick the matching column from your list.
3. Click **Check articles**. No email is needed: the app uses a default contact address for Unpaywall and Crossref. You can enter your own, or an OpenAlex key, under **Advanced settings**.
4. **Review the results** in the table.

## Reading the results

| Result | Meaning |
|---|---|
| **Found** | At least one term (award, programme or project) appeared. The table shows where. |
| **Not found** | No term appeared in the public records. If the notes say "Metadata only", check the PDF. |
| **Not verified** | The DOI could not be identified, or a database did not respond. Run the check again to retry. |

**Preprints:** if a PID is a preprint (arXiv, bioRxiv, medRxiv, Research Square, SSRN, etc.), the app finds the published version through Crossref, DataCite or OpenAlex and checks that one instead. Both DOIs are shown. If there is no published version yet, the results refer to the preprint and the notes say so.

**Trusted repository** (Horizon Europe Model Grant Agreement): **Yes** if the accepted manuscript or published version is in Zenodo, HAL, <intR>²Dok, DANS, arXiv, Europe PMC or the OAPEN Library. **Check manually** for institutional or other repositories, or a preprint-only deposit. Generic platforms such as ResearchGate do not count.

**Other MSCA grants** (possible double funding): Horizon Europe grant numbers (101xxxxxx) found in the article's records or open full text, other than the ones you entered, that CORDIS lists as Marie Skłodowska-Curie Actions. Each one links to its CORDIS page.

## Data sources

All sources are public and free.

| Source | Used for |
|---|---|
| [Unpaywall](https://unpaywall.org) | Open access status (main source) |
| [Crossref](https://www.crossref.org) | DOI search by title, funders and award numbers |
| [OpenAlex](https://openalex.org) | Funders and awards, open access fallback |
| [Europe PMC](https://europepmc.org) | Grants, PubMed IDs and open access full text (reference lists are ignored) |
| [DataCite](https://datacite.org) | DOIs not registered with Crossref, such as Zenodo and arXiv |
| [OpenAIRE](https://graph.openaire.eu) | Links to EU projects, and grant programmes if CORDIS is unreachable |
| [CORDIS](https://cordis.europa.eu) | Programme of each grant number found (MSCA or not) |

## Privacy

- Your file is read in your browser and is not uploaded. Funding terms are never sent anywhere.
- Article identifiers are sent to the databases above, and grant numbers found in the articles are sent to CORDIS or OpenAIRE. Without an identifier, the title or citation is sent to Crossref, so do not include confidential or unpublished titles.
- A contact email is sent to Unpaywall and Crossref: the app's default, or yours if you enter one. The optional OpenAlex key is sent only to OpenAlex. Anything you enter is remembered only in your browser.
- There are no analytics or cookies.

## Limitations

- Results depend on what publishers register. Funding may be acknowledged in an article without appearing in these databases.
- Short acronyms can match unrelated text, so check the highlighted excerpt.
- Open access means a free version exists. It does not by itself show compliance with a funder's policy.
- Databases limit request rates, so long lists take a while.

Use the results as a first screening, not as formal proof of compliance. 

**This is an independent tool, not affiliated with any of these services or any funder.**

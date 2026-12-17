# Bibliography check: `references.bib`

Checked on 2026-12-17. All 61 entries in `references.bib` were checked against Crossref (`api.crossref.org`). The corrected copy is in `references_checked.bib`. The original `references.bib` and all `.tex` files were not changed.

## Important limitation: DBLP could not be used

Every request to `dblp.org`, both the search API and the `/rec/<key>.bib` export, returned HTTP 202 with an anti-bot challenge page ("Making sure you're not a bot!") instead of data. I did not try to get around the challenge. As a result:

* **Crossref is the only external source used.** Each correction below cites a Crossref DOI. No DBLP keys appear in this report, and no DBLP BibTeX was used.
* Corrected entries keep the original keys, entry types and field layout. Only the fields Crossref confirmed were changed or added.
* Crossref does not return LNCS series volume numbers, and it has no records for USENIX Security papers, CEUR-WS papers or arXiv preprints. Those fields and entries are therefore marked as unconfirmed, not as correct. Re-checking them on DBLP from a normal browser is recommended (see "Fields left unconfirmed").

## Summary

| Status | Count | Meaning |
|---|---|---|
| WRONG | 7 | A factual field differs from the authoritative record (author, title, year, pages or DOI) |
| NOT FOUND | 5 | No authoritative record could be reached (no Crossref record, DBLP blocked) |
| MINOR | 22 | Data is correct but incomplete: mostly missing DOIs, sometimes missing pages, publisher or series, or name/capitalisation form |
| OK | 27 | 10 confirmed against Crossref; 17 are standards, websites, software, theses or the author's own artifacts, checked for plausibility only (not in DBLP) |
| **Total cited** | **61** | |

* **Cited keys:** all 61 entries are cited in `frontmatter/`, `mainmatter/` (including every `mainmatter/6/sec/*.tex` file reached through `payment.tex` and `appendix/A/appA.tex`) or `appendix/`. `thesis/unused/` was ignored.
* **Unused entries** (in the `.bib` but never cited): **none**.
* **Cited keys missing from the `.bib`:** none.
* **Duplicates** (one work under two keys): **none**. These related pairs are distinct works and are correct as separate entries:
  * `cpsa2009` (the tool) and `liskov2016cpsa` (its manual)
  * `clulow2003thesis` and `clulow2003security`
  * `centenaro2009pin` and `centenaro2013type`
  * `busi2025strandsrocq` and `busi2025strandsrocqrepo`
  * each `*supp` artifact and its paper

## WRONG entries (fix these)

| Key | Status | What differs (old -> correct) | Source |
|---|---|---|---|
| `basin2022tamarin` | WRONG | **DOI does not exist** (Crossref 404): `10.1109/MSEC.2022.3153648` -> `10.1109/MSEC.2022.3154689`. Other fields match. | Crossref DOI 10.1109/MSEC.2022.3154689 |
| `delaune2010formal` | WRONG | **Title** is missing a word: "Formal Analysis of PKCS#11 and Proprietary Extensions" -> "Formal **Security** Analysis of PKCS#11 and Proprietary Extensions". The old title is close to the CSF 2008 paper "Formal Analysis of PKCS#11" (10.1109/CSF.2008.16), so make sure the journal version is the one intended. | Crossref DOI 10.3233/JCS-2009-0394 |
| `stanleyoakes2017pkcs` | WRONG | **Author given name**: "Stanley-Oakes, Rebecca" -> "Stanley-Oakes, Ryan". Also added `series = {LNCS}`. | Crossref DOI 10.1007/978-3-319-70972-7_8 |
| `busi2025strandsrocq` | WRONG | **Pages**: `1--14` -> `33--48`. | Crossref DOI 10.1109/CSF64896.2025.00022 |
| `kruger2019crysl` | WRONG | **Year**: 2019 -> 2021. The paper was online early access in 2019 and appeared in vol. 47, no. 11 in Nov 2021. **Added** `volume = {47}`, `number = {11}`, `pages = {2382--2400}`. | Crossref DOI 10.1109/TSE.2019.2948910 |
| `froschle2011concepts` | WRONG | **Year**: 2011 -> 2012. FAST 2011 took place in 2011, but LNCS 7140 (revised selected papers) was published in 2012, per Crossref. DBLP may list 2011, so check there if you prefer the event year. | Crossref DOI 10.1007/978-3-642-29420-4_9 |
| `litos2026` | WRONG | **Authors** incomplete: the first author is missing and the second is abbreviated. "Stefański, R. and Litos, O. S. T." -> "Fabiański, Grzegorz and Stefański, Rafał and Litos, Orfeas Stefanos Thyfronitis". This resolves the `% TODO (Sana)` comment, which is dropped in `references_checked.bib`. Also added `series = {LNCS}` and the DOI. Title, pages (3–20), year and venue (FC 2026) are confirmed. | Crossref DOI 10.1007/978-3-032-07024-1_1 |

## NOT FOUND entries

| Key | Status | What differs / notes | Source |
|---|---|---|---|
| `busi2025itasec` | NOT FOUND | No Crossref record (CEUR-WS volumes have no DOIs) and DBLP was blocked. The entry has no CEUR volume number, pages or URL. Add `volume` (CEUR-WS Vol-NNNN), `pages` and `url` from ceur-ws.org or DBLP. | – |
| `busi2026nordsec` | NOT FOUND | No Crossref record yet; the NordSec 2026 proceedings may not be indexed. Entry left unchanged. Add DOI, pages and LNCS volume once published. | – |
| `girol2020noise` | NOT FOUND | USENIX Security papers have no DOI or Crossref record, and DBLP was blocked. Author list, title and venue look right but could not be confirmed. Pages are missing. | – |
| `jacomme2023edhoc` | NOT FOUND | Same as above (USENIX Security 2023, no DOI). Pages are missing and unconfirmed. | – |
| `smith2022` | NOT FOUND | arXiv preprint 2201.08686. arXiv IDs are not in Crossref and arxiv.org is not reachable from this environment. Title and author list unconfirmed. Check whether a peer-reviewed version exists and cite that instead. | – |

## MINOR entries (corrected in `references_checked.bib`)

| Key | Status | What differs (old -> correct) | Source |
|---|---|---|---|
| `meier2013tamarin` | MINOR | Missing DOI -> added `10.1007/978-3-642-39799-8_48` | Crossref |
| `dolev1983security` | MINOR | Missing DOI -> added `10.1109/TIT.1983.1056650` (not the FOCS 1981 version, 10.1109/SFCS.1981.32) | Crossref |
| `cremers2017tls` | MINOR | Missing DOI -> added `10.1145/3133956.3134063`; added `publisher = {ACM}` | Crossref |
| `gonzalez2015maude` | MINOR | Missing DOI -> added `10.1007/978-3-319-27152-1_5`; added `series = {LNCS}` | Crossref |
| `thayer1998strand` | MINOR | First author surname incomplete: "Thayer, F. Javier" -> "{Thayer F{\'a}brega}, F. Javier" (Crossref lists "F.J.T. Fabrega"; the JCS 1999 version lists "F. Javier Thayer Fábrega") | Crossref DOI 10.1109/SECPRI.1998.674832 |
| `gul2026csr` | MINOR | Missing DOI, pages, publisher -> added `10.1109/CSR69374.2026.11760055`, `238--243`, `IEEE`. Authors and title match. | Crossref |
| `blanchet2016proverif` | MINOR | Missing DOI -> added `10.1561/3300000004` | Crossref |
| `bhargavan2017tls` | MINOR | Missing DOI and pages -> added `10.1109/SP.2017.26`, `483--502`, publisher IEEE | Crossref |
| `wickert2022fix` | MINOR | Missing DOI -> added `10.1109/TrustCom56396.2022.00051` | Crossref |
| `tikhomirov2020` | MINOR | Missing DOI -> added `10.1109/EuroSPW51379.2020.00059`; publisher IEEE | Crossref |
| `malavolta2019` | MINOR | Missing DOI -> added `10.14722/ndss.2019.23330` | Crossref |
| `aumayr2021` | MINOR | Missing DOI -> added `10.1007/978-3-030-92075-3_22` | Crossref |
| `grundmann2026` | MINOR | Missing DOI -> added `10.1007/978-3-032-10794-7_16`; added `series = {LNCS}`. Year kept as 2026 (print); Crossref gives an online date of 2025-11-16. | Crossref |
| `blanchet2006` | MINOR | Missing DOI -> added `10.1109/SP.2006.1`; publisher IEEE. Crossref's page field is garbled ("15 pp.-154"), so pages 140–154 were kept. | Crossref |
| `barthe2011` | MINOR | Missing DOI -> added `10.1007/978-3-642-22792-9_5`. The entry has `series = {LNCS}` but no `volume`; Crossref does not give it. Name form "Béguelin, Santiago Zanella" matches this Crossref record; other records use "Zanella Béguelin". Left as is. | Crossref |
| `baelde2021` | MINOR | Missing DOI -> added `10.1109/SP40001.2021.00078`; publisher IEEE | Crossref |
| `jeanteur2024` | MINOR | Missing DOI -> added `10.1109/SP54263.2024.00246` | Crossref |
| `blanchet2001` | MINOR | Missing DOI -> added `10.1109/CSFW.2001.930138` | Crossref |
| `lipp2019` | MINOR | Missing DOI -> added `10.1109/EuroSP.2019.00026`; publisher IEEE | Crossref |
| `mccorry2019` | MINOR | Missing DOI -> added `10.1145/3318041.3355461` | Crossref |
| `backes2017` | MINOR | Missing DOI and pages -> added `10.1109/EuroSP.2017.12`, `76--91`; title capitalisation "its Application" -> "Its Application" (as in the record); publisher IEEE | Crossref |
| `kiayias2020` | MINOR | Missing DOI and pages -> added `10.1109/CSF49147.2020.00031`, `334--349`; publisher IEEE | Crossref |

## OK entries

### Confirmed against Crossref (no change)

| Key | Status | Notes | Source |
|---|---|---|---|
| `cortier2022sources` | OK | All fields match | Crossref DOI 10.3233/JCS-210053 |
| `bortolozzo2010attacking` | OK | All fields match | Crossref DOI 10.1145/1866307.1866337 |
| `centenaro2009pin` | OK | All fields match | Crossref DOI 10.1007/978-3-642-04444-1_4 |
| `dax2019wrap` | OK | Authors, title, year and DOI match. Pages are missing; Crossref's page field is corrupt ("62-6215"), so none were added. | Crossref DOI 10.1109/CSF.2019.00012 |
| `kunnemann2015backward` | OK | All fields match | Crossref DOI 10.1007/978-3-662-46666-7_12 |
| `focardi2021strands` | OK | All fields and editors match | Crossref DOI 10.1007/978-3-030-91631-2_10 |
| `clulow2003security` | OK | All fields match ("PKCS #11" spacing only) | Crossref DOI 10.1007/978-3-540-45238-6_32 |
| `focardi2011introduction` | OK | All fields match (the volume is LNCS; the entry has no `series`, which is optional) | Crossref DOI 10.1007/978-3-642-23082-0_2 |
| `centenaro2013type` | OK | All fields match | Crossref DOI 10.3233/JCS-130479 |
| `focardi2021cloud` | OK | All fields match | Crossref DOI 10.1145/3460120.3484785 |

### Not in DBLP: plausibility check only (URL, title, year)

| Key | Status | Notes |
|---|---|---|
| `busi2025itasecsupp` | OK | Author's own artifact; Google Sites URL; consistent with `busi2025itasec` |
| `busi2025strandsrocqrepo` | OK | Author's own artifact; GitHub URL; title consistent with the CSF 2025 paper |
| `gul2026csrsupp` | OK | Author's own artifact; consistent with `gul2026csr` (now confirmed in Crossref) |
| `busi2026nordsecsupp` | OK | Author's own artifact. The DOI `10.5281/zenodo.23415951` is a Zenodo (DataCite) DOI, so Crossref returns 404 as expected. It could not be resolved from here; check that it resolves before submission. |
| `clulow2003thesis` | OK | MSc thesis, University of Natal, Durban, 2003; no DOI (not in Crossref) |
| `cpsa2009` | OK | MITRE CPSA on Hackage; plausible |
| `liskov2016cpsa` | OK | MITRE CPSA manual; plausible |
| `steel2014proposal` | OK | OASIS PKCS#11 TC mailing-list archive URL (2014-08); plausible |
| `oasis2022pkcs11` | OK | OASIS PKCS#11 v3.1 Committee Specification 01 (2022); URL pattern correct |
| `perrin2018noise` | OK | Noise spec (revision 34, 2018); URL correct |
| `schneier1996applied` | OK | Applied Cryptography, 2nd ed., Wiley, 1996. Crossref only has the 2015 20th-anniversary reissue (10.1002/9781119183471); the 1996 edition has no DOI. |
| `nakamoto2008` | OK | Bitcoin whitepaper, bitcoin.org URL |
| `poon2016` | OK | Lightning Network paper (2016 version), lightning.network URL |
| `oneml2026` | OK | Wayback Machine snapshot dated 2026-08-10, so year 2026 is consistent |
| `bolts` | OK | GitHub `lightning/bolts`; living spec, so year 2026 = access year |
| `bip11` | OK | BIP 11, Gavin Andresen, 2011; URL correct |
| `bip141` | OK | BIP 141, Lombrozo, Lau and Wuille, 2015; URL correct |

## Fields left unconfirmed (not changed, since no data was invented)

* **LNCS volume numbers** already in the file (`meier2013tamarin` 8044, `centenaro2009pin` 5789, `kunnemann2015backward` 9036, `focardi2021strands` 13066, `clulow2003security` 2779, `froschle2011concepts` 7140, `aumayr2021` 13091) are kept as they were. Crossref confirms the series is LNCS but does not return volume numbers.
* **LNCS volume numbers still missing:**
  * `stanleyoakes2017pkcs`, `gonzalez2015maude`, `barthe2011`, `grundmann2026`, `litos2026`: `series = {LNCS}` is set but `volume` is missing
  * `focardi2011introduction`: neither `series` nor `volume` is set

  None were added because no reachable source confirmed them.
* **Missing pages:** `dax2019wrap` (Crossref data corrupt), `girol2020noise` and `jacomme2023edhoc` (USENIX), `busi2025itasec` (CEUR), `malavolta2019` (NDSS papers have no pages).
* **Missing CEUR volume:** `busi2025itasec`.

## Compile check

I installed `latexmk`, `biber` (2.19), `texlive-latex-extra`, `texlive-publishers` and `texlive-lang-greek` with apt-get. I then copied the thesis folder to a temporary directory outside the repo, overwrote `references.bib` there with `references_checked.bib`, and ran `latexmk -pdf -interaction=nonstopmode thesis.tex`.

* **Result: success.** latexmk exited with code 0 and produced `thesis.pdf` (181 pages).
* **Biber 2.19: 0 errors, 0 warnings** in `thesis.blg`.
* All 61 entries were written to `thesis.bbl`, and `thesis.log` has no undefined citations.

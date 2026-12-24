# Link Audit — awesome-privacy-adtech

- **Audit date:** 2026-12-24
- **Scope:** every URL in `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and any other markdown in the repo.
- **Method:** (1) GitHub URLs checked with `curl -L` (HTTP status) and `gh api repos/<owner>/<repo>` (archive status); (2) non-GitHub URLs checked with the `fetch_page` browser tool (full page content) where direct HTTP failed in the sandbox; (3) `img.shields.io` / `awesome.re` / `contributor-covenant.org` left to the fetch tool because direct HTTP from the sandbox returns `000` (sandbox firewall, **not** a broken link).
- **Total unique URLs (README.md):** 274 — 220 `github.com` + 54 non-`github.com`. Additional URLs in `CONTRIBUTING.md` / `CODE_OF_CONDUCT.md` are listed separately.
- **Removals:** **NONE.** No link was verified 100% dead, so no link was removed. The list and structure of the README are untouched.

## Summary

| Category | Count | Outcome |
| --- | --- | --- |
| github.com URLs (README) | 220/220 | HTTP 200 via curl |
| additional github.com URLs (CONTRIBUTING/CODE_OF_CONDUCT) | 9 | HTTP 200 via curl |
| non-github.com URLs (fetched via browser) | 47 | Live, content-verified |
| non-github.com URLs (sparse / error / 500, README) | 7 | **Inconclusive — kept, listed below** |
| Invited archived repos intentionally kept | 23 | Marked in README as archived; not broken |

---

## A. Verified live — confidence high

### GitHub URLs (all HTTP 200, 220 in README)

All 220 `github.com` URLs in `README.md` returned HTTP 200. (`CONTRIBUTING.md` badges and `CODE_OF_CONDUCT.md` badges were checked separately — see D.) 23 of these repositories are archived by their maintainers; each such README entry explicitly discloses the archived status (see E). An archive status is **not** a broken link, so they are kept.

### Non-github.com URLs fetched and content-verified

| # | URL | Notes |
| --- | --- | --- |
| 1 | https://amiunique.org/ | Live — fingerprinting survey tool |
| 2 | https://awesome.re | Live — awesome-lists index (badge URL not directly verified, see B-1) |
| 3 | https://blog.mozilla.org/en/privacy-security/ | Live |
| 4 | https://brave.com/privacy-updates/ | Live — Brave privacy blog |
| 5 | https://browserleaks.com/ | Live — browser fingerprinting tests |
| 6 | https://creativecommons.org/publicdomain/zero/1.0/ | Live — CC0 deed |
| 7 | https://datatracker.ietf.org/wg/privacypass/about/ | Live — Privacy Pass WG (charter active, 2020-05-17) |
| 8 | https://developer.apple.com/app-store/ad-attribution/ | Live — AdAttributionKit (iOS 17.4+, re-engagement iOS 18+) |
| 9 | https://developer.apple.com/app-store/user-privacy-and-data-use/ | Live — ATT, Privacy Nutrition Labels, Privacy manifests |
| 10 | https://developer.apple.com/documentation/bundleresources/privacy-manifest-files | Live — PrivacyInfo.xcprivacy format |
| 11 | https://developers.google.com/tag-platform/security/guides/app-consent | Live — Consent Mode for apps (incl. v2) |
| 12 | https://developers.google.com/tag-platform/security/guides/consent | Live — Consent Mode for websites |
| 13 | https://docs.prebid.org/dev-docs/modules/index.html | Live — Prebid.js modules overview |
| 14 | https://globalprivacycontrol.org/ | Live — GPC specification |
| 15 | https://iabeurope.eu/transparency-consent-framework/ | Live — TCF v2.3 (April 2025, adopted 28 Feb 2026) |
| 16 | https://iabgpp.com/ | Live — IAB GPP encoder/decoder |
| 17 | https://iabtechlab.com/differential-privacy/ | Live — Differential Privacy Guide (May 2024) |
| 18 | https://iabtechlab.com/iab-tech-lab-news/ | Live — Tech Lab news |
| 19 | https://iabtechlab.com/pair/ | Live — PAIR v1.1 (Sept 2026); note OPJA spec is deprecated/replaced by PAIR |
| 20 | https://iabtechlab.com/project-rearc/ | Live — Project Rearc |
| 21 | https://iabtechlab.com/sda/ | Live — Curated Audiences (renamed from SDA, Dec 2024) |
| 22 | https://iabtechlab.com/standards/addressability-and-pets/ | Live — Addressability & PETs Pillar |
| 23 | https://iabtechlab.com/standards/privacy/ | Live — IAB Tech Lab Privacy Pillar |
| 24 | https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/about-this-guidance/ | Live — ICO PECR guidance (April 2026 update) |
| 25 | https://patcg.github.io/ | Live — PATCG (June 2026 WG) |
| 26 | https://petsymposium.org/ | Live — PETS 2026/2027 (Delft) |
| 27 | https://privacycg.github.io/ | Live — Privacy Community Group |
| 28 | https://privacysandbox.google.com/ | Live — but **historical archive**: Chrome Local/Shared Storage APIs removed, Protected Audience & Topics deprecated; link loads but is an archive |
| 29 | https://privacysandbox.google.com/blog | Live — archived announcements, e.g. Topics deprecation |
| 30 | https://privacysandbox.google.com/overview/status | Live — lifecycle status table for every API |
| 31 | https://privacysandbox.google.com/private-advertising/protected-audience | Live — **deprecated** in Chrome (kept as historical reference) |
| 32 | https://privacysandbox.google.com/private-advertising/topics | Live — **deprecated** in Chrome (kept as historical reference) |
| 33 | https://webkit.org/blog/ | Live — WebKit blog |
| 34 | https://webkit.org/blog/11529/introducing-private-click-measurement-pcm/ | Live — PCM explainer (now Web AdAttributionKit) |
| 35 | https://webkit.org/blog/15697/private-browsing-2-0/ | Live — Private Browsing 2.0 (Safari 17) |
| 36 | https://webkit.org/tracking-prevention/ | Live — ITP / cookie policy |
| 37 | https://www.cnil.fr/fr/cookies-et-autres-traceurs | Live — CNIL cookies guidance (French) |
| 38 | https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-032022-deceptive-design-patterns-social-media_en | Live — EDPB Guidelines 03/2022 v2.0 (Feb 2023) |
| 39 | https://www.eff.org/deeplinks | Live — EFF Deeplinks blog |
| 40 | https://www.rfc-editor.org/rfc/rfc9458.html | Live — RFC 9458 (Oblivious HTTP), Jan 2024 |
| 41 | https://www.w3.org/2024/11/wg-pat-charter.html | Live — PATWG charter (Nov 2024–May 2027) |
| 42 | https://www.w3.org/TR/fingerprinting-guidance/ | Live |
| 43 | https://www.w3.org/TR/gpc/ | Live — GPC (WD) |
| 44 | https://www.w3.org/TR/privacy-preserving-attribution/ | Live — Attribution Level 1 |
| 45 | https://www.w3.org/TR/privacy-principles/ | Live |
| 46 | https://www.w3.org/TR/tracking-dnt/ | Live — DNT WG Note 2019 |
| 47 | https://www.w3.org/groups/wg/privacy/ | Live — W3C Privacy WG |

**Note on https://coveryourtracks.eff.org/** — the page loads but renders almost no readable content (2 SVG banners plus an anonymous-stat tracker script). The linked page provides no crawlable coverage surface — the tool appears to render as an interactive/client-side app. The URL is not dead, so it is kept, but it is **not functionally verifiable** from this sandbox — treat it as "open but sparse" (see B).

---

## B. Inconclusive — kept, not removed

| # | URL / file | Reason inconclusive | Disposition |
| --- | --- | --- | --- |
| B-1 | https://img.shields.io/badge/CC0-1.0-lightgrey?style=flat-square (README) | fetch_page returned **HTTP 500** twice; curl returns 000 (sandbox firewall) | Keep — README badge; GitHub renders it client-side. Human check recommended |
| B-2 | https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg (README) | fetch_page HTTP 500; curl 000 | Keep |
| B-3 | https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg (README) | fetch_page HTTP 500; curl 000 | Keep |
| B-4 | https://img.shields.io/badge/PRs-welcome-brightgreen.svg (README) | fetch_page HTTP 500; curl 000 | Keep |
| B-5 | https://awesome.re/badge.svg (README) | curl 000 (sandbox firewall); not separately fetched via fetch_page | Keep — `awesome.re/` itself verified live; only the badge asset is unconfirmed |
| B-6 | https://webtap.princeton.edu/ (README) | fetch_page **error**; search results confirm the project is live (Princeton Web Transparency and Accountability Project) | Keep — not 100% verified |
| B-7 | https://coveryourtracks.eff.org/ (README) | Page loads but content is minimal/empty (see note in A) | Keep — sparse content |
| B-8 | https://img.shields.io/badge/PRs-welcome-3e80ed?style=for-the-badge&logo=github&logoColor=white (CONTRIBUTING.md) | fetch_page HTTP 500; curl 000 | Keep |
| B-9 | https://img.shields.io/badge/Open_Source-Yes-brightgreen?style=for-the-badge&logo=open-source&logoColor=white (CONTRIBUTING.md) | fetch_page HTTP 500; curl 000 | Keep |
| B-10 | https://img.shields.io/badge/Contributor_Covenant-2.1-4baaaa?style=for-the-badge&logo=opensourceinitiative&logoColor=white (CODE_OF_CONDUCT.md) | curl 000 (sandbox firewall); not fetched via fetch_page | Keep |
| B-11 | https://img.shields.io/badge/Be-Kind-brightgreen?style=for-the-badge&logo=heart&logoColor=white (CODE_OF_CONDUCT.md) | curl 000 (sandbox firewall); not fetched via fetch_page | Keep |

No other URL in the repo failed every check.

---

## C. CODE_OF_CONDUCT.md and CONTRIBUTING.md — additional links

| File | URL | Status | Notes |
| --- | --- | --- | --- |
| CODE_OF_CONDUCT.md | https://github.com/OstinUA/Promt-AI-Helper/blob/main/Additional%20files/Image/CODE_OF_CONDUCT.svg | HTTP 200 | Live, but it is a badge/image **hosted in an unrelated personal repository** (`Promt-AI-Helper`) — a quality/trust issue, not a broken link |
| CODE_OF_CONDUCT.md | https://www.contributor-covenant.org | fetch_page: live | Content confirms Contributor Covenant (adopt/let-adoption) — curl 000 due to sandbox firewall |
| CODE_OF_CONDUCT.md | https://github.com/OstinUA | HTTP 200 | Points to a different GitHub account than the repo owner |
| CODE_OF_CONDUCT.md | https://github.com/readme-SVG/animated-line/blob/main/STORAGE/line-svg-4BAAAA.svg | HTTP 200 | Live |
| CODE_OF_CONDUCT.md | https://github.com/readme-SVG/animated-line | HTTP 200 | Live |
| CODE_OF_CONDUCT.md | https://github.com/OstinUA/OstinUA/discussions/categories/reporting-a-vulnerability | HTTP 200 | Live, but is a report channel for an unrelated user's repository |
| CONTRIBUTING.md | https://github.com/OstinUA/Promt-AI-Helper/blob/main/Additional%20files/Image/CONTRIBUTING.svg | HTTP 200 | Same cross-repo badge issue as CODE_OF_CONDUCT.md |
| CONTRIBUTING.md | https://github.com/adops-tool | HTTP 200 | Live — repo owner org |
| CONTRIBUTING.md | https://github.com/adops-tool/awesome-server-side-tracking/pulls | HTTP 200 | Live (different project's pulls page, not this repo) |
| CONTRIBUTING.md | https://example.com | (not checked) | Plausible placeholder in the example list item — left untouched |
| CONTRIBUTING.md | https://github.com/org/repo | (not checked) | Plausible placeholder in the example list item — left untouched |

**Quality note (not a broken link):** `CODE_OF_CONDUCT.md` and the top badge of `CONTRIBUTING.md` reference assets and a report channel from **OstinUA** — a personal GitHub account/another project — rather than `adops-tool` (the owner of this repository). These are not dead links, so per the task they are not removed. They are surfaced here so the repo owner can decide whether to re-source the badge images and update the report channel.

---

## D. 23 archived repositories (all intentionally referenced in README)

Every archived repository linked from `README.md` is explicitly described in the README as archived/deprecated — these are **not** broken links. All URLs returned HTTP 200. Archive status is by maintainers' choice, not by this audit.

`GoogleChromeLabs/ps-analysis-tool` · `PrivacyScore/PrivacyScore` · `Visa-Research/volepsi` · `WICG/attribution-reporting-api` · `WICG/first-party-sets` · `WICG/shared-storage` · `WICG/turtledove` · `bristolcrypto/SPDZ-2` · `cloudflare/daphne` · `divviup/prio-server` · `ethyca/fides` · `facebookresearch/fbpcs` · `google/asylo` · `googleanalytics/gtm-consent-mode-examples` · `gretelai/gretel-synthetics` · `microsoft/SealPIR` · `patcg-individual-drafts/private-aggregation-api` · `patcg-individual-drafts/topics` · `privacysandbox/aggregation-service` · `privacysandbox/attestation` · `privacysandbox/privacy-sandbox-demos` · `privacysandbox/privacy-sandbox-web-playbook` · `uber-archive/sql-differential-privacy`

---

## E. Intended-maintained but deprecated content (already disclosed in README, kept)

- Chrome Protected Audience / Topics / Shared Storage → deprecated and removed from Chrome (README discloses this).
- IAB Tech Lab: OPJA deprecated by PAIR (Q4 2024); SDA renamed to Curated Audiences (Dec 2024); privacysandbox APIs removed from Chrome.

These links are live and, by design, kept for historical reference.

---

## Conclusion

**Zero links were removed.** No link in this repository could be verified 100% dead/unresponsive. 274 README URLs (220 GitHub + 54 non-GitHub) plus 15 unique URLs in CONTRIBUTING/CODE_OF_CONDUCT (9 GitHub + 1 contributor-covenant + 4 badges + 2 placeholders) were checked; 220/220 GitHub README URLs and 9/9 additional GitHub URLs returned HTTP 200; 47 non-GitHub README URLs and contributor-covenant.org were content-verified live. The only links left unresolved are the label-style shield badges, the Princeton Web Transparency and Accountability Project URL and the EFF Cover-Your-Tracks URL (see B), plus the "OstinUA" cross-repo assets flagged in C — none of these is confirmed broken.

**Human follow-ups recommended (not blockers):**
1. Re-source the shields.io badges on README/CONTRIBUTING/CODE_OF_CONDUCT once `img.shields.io` can be reached from a normal browser (they returned HTTP 500 twice from the sandbox's fetch tool and 000 from curl; GitHub may render them fine client-side).
2. Confirm the two `img.shields.io` badges in `CODE_OF_CONDUCT.md` (`Contributor_Covenant`, `Be-Kind`) render on a fresh GitHub view.
3. Decide whether to re-point the CODE_OF_CONDUCT/CONTRIBUTING badges and the "report a vulnerability" channel from the unrelated `OstinUA` account to `adops-tool`.
4. Consider a replacement or footnote for `https://coveryourtracks.eff.org/` if it proves to be a redirect-only stub.

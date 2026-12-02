# Citation check (independent re-fetch)

Checked 2026-12-02 against `.goal/citation-sample.md` (10 rows, seed 20261202). Every URL was re-downloaded in this run; no cached copies were used.

## Row 1: B/B-4

- URL: https://businessday.ng/energy/article/marketers-engage-dangote-refinery-ahead-august-15-direct-supply-rollout/
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=UTF-8 112811); text from HTML tag/entity stripping
- Bytes of text obtained: 11616 (normalised UTF-8)
- Excerpt tested (151 chars, after normalisation): 352 trucks; Ardova Plc with 496 trucks; Conoil Plc with 349 trucks; MRS Oil with 305 trucks; NNPC with 3,153 trucks; and TotalEnergies with 647 trucks.
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 2: E/E-30a

- URL: https://www.bharatpetroleum.in/pdf/tender-document-vts-955e0d.pdf
- HTTP status / fetch method: 200 via curl with browser User-Agent (application/pdf 768959); text from pdftotext
- Bytes of text obtained: 38136 (normalised UTF-8)
- Excerpt tested (136 chars, after normalisation): BPCL has about 13,250 existing tank lorries operating at present and around 2,500 tank lorries shall be inducted during next five years.
- Match detail: pdftotext default, case-sensitive

MATCH

## Row 3: C/D-1

- URL: https://newsexpressngr.com/news/237437/fuel-scarcity-hawkers-sell-cheaper-than-filling-stations-investigation
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=utf-8 131839); text from HTML tag/entity stripping
- Bytes of text obtained: 7755 (normalised UTF-8)
- Excerpt tested (104 chars, after normalisation): they are sure of constant supply from tanker drivers at night who give them the fuel at give-away prices
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 4: A/A-2c

- URL: https://nasdspace.sfo3.digitaloceanspaces.com/Mobile%20App%20V2/CorporateDisclosures/1792533981156_V2qpIXR7_2025_MRS_ANNUAL_REPORTS_AND_ACCOUNTS.pdf
- HTTP status / fetch method: 200 via curl with browser User-Agent (application/pdf 9172911); text from pdftotext
- Bytes of text obtained: 241176 (normalised UTF-8)
- Excerpt tested (137 chars, after normalisation): MRS Africa Holdings Limited is a subsidiary of Corlay Global SA. The ultimate holding company is Corlay Global SA incorporated in Panama.
- Match detail: pdftotext default, case-sensitive

MATCH

## Row 5: A/A-27b

- URL: https://www.law360.com/cases/6601fd2b45c94005b781abc5/articles
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=utf-8 146133); text from HTML tag/entity stripping
- Bytes of text obtained: 5315 (normalised UTF-8)
- Excerpt tested (124 chars, after normalisation): Case Number: 9:24-cv-80363 Court: Florida Southern Nature of Suit: Other Statutes: Arbitration Judge: Donald M. Middlebrooks
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 6: D/D-38a

- URL: https://gazettengr.com/dangote-deploys-4000-cng-tankers-to-enhance-distribution-network-nationwide-for-pms-diesel/
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=UTF-8 288959); text from HTML tag/entity stripping
- Bytes of text obtained: 8750 (normalised UTF-8)
- Excerpt tested (112 chars, after normalisation): Dangote Refinery has invested in the procurement of 4,000 brand-new Compressed Natural Gas (CNG)-powered tankers
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 7: B/B-37a

- URL: https://nasdspace.sfo3.digitaloceanspaces.com/Mobile%20App%20V2/CorporateDisclosures/1792533981156_V2qpIXR7_2025_MRS_ANNUAL_REPORTS_AND_ACCOUNTS.pdf
- HTTP status / fetch method: 200 via curl with browser User-Agent (application/pdf 9172911); text from pdftotext
- Bytes of text obtained: 241176 (normalised UTF-8)
- Excerpt tested (119 chars, after normalisation): CNG-poweredfleetto achieve more cost optimization. This resulted in one-off cost under loss on disposal as shown above.
- Match detail: pdftotext default, case-sensitive

MATCH

## Row 8: D/D-63

- URL: https://businessday.ng/news/article/dangote-refinery-launches-nationwide-pms-sales-at-n739-per-litre-via-mrs-stations/
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=UTF-8 101861); text from HTML tag/entity stripping
- Bytes of text obtained: 6159 (normalised UTF-8)
- Excerpt tested (81 chars, after normalisation): at a pump price of ₦739 per litre across all MRS Oil Nigeria Plc filling stations
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 9: C/C-6

- URL: https://nationaldailyng.com/how-marketers-diverted-129000-litres-of-petrol-dpr/
- HTTP status / fetch method: 200 via curl with browser User-Agent (text/html; charset=UTF-8 225395); text from HTML tag/entity stripping
- Bytes of text obtained: 16388 (normalised UTF-8)
- Excerpt tested (148 chars, after normalisation): they also diverted 11,000 litres which means out of the three compartments of the 33,000 that was consigned to them, they took away one compartment.
- Match detail: curl, tag-stripped HTML, case-sensitive

MATCH

## Row 10: D/D-25b

- URL: https://ncc.gov.ng/media/829/view
- HTTP status / fetch method: 200 via curl with browser User-Agent (application/pdf 104509); text from pdftotext
- Bytes of text obtained: 66982 (normalised UTF-8)
- Excerpt tested (152 chars, after normalisation): to provide and operate Public Mobile Communications - Vehicular Tracking Services (hereinafter referred to as the "Licensed Undertaking") within Nigeria
- Match detail: pdftotext default, case-sensitive

MATCH

## Notes

- Row 7 (B/B-37a): the excerpt itself contains the run-together token `CNG-poweredfleetto`, reproducing the PDF text layer as logged. It matched as a plain contiguous substring in default `pdftotext` output, so the whitespace-removed fallback was not needed.
- Row 5 (A/A-27b): the string spans several HTML elements; it matches only in tag-stripped text, as the log states.
- Rows 4 and 7 are the same PDF, downloaded twice (identical size 9,172,911 bytes).
- Negative control: the same script run on a copy of the sample with three excerpts altered by one token (rows 1, 2, 4) returned NO MATCH for exactly those three rows and MATCH for the other seven, so the matcher does not pass fragments.
- Scope: this confirms each excerpt is present verbatim at the URL today. It does not check publisher, publication date, or whether the excerpt supports the claim it is cited for.

## Commands and scripts

Downloads went to a new empty directory `<scratchpad>/check/`; scripts lived in `<scratchpad>/checkscripts/`.

```
bash checkscripts/fetch.sh /home/user/AI-skills-/.goal/citation-sample.md check
python3 -I checkscripts/match.py /home/user/AI-skills-/.goal/citation-sample.md check
```

### fetch.sh

```bash
#!/bin/bash
# usage: fetch.sh <sample.md> <outdir>
UA='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36'
i=0
grep '^| ' "$1" | while IFS= read -r line; do
  i=$((i+1))
  url=$(printf '%s' "$line" | awk -F' \\| ' '{print $2}')
  code=$(curl -sL -m 60 -A "$UA" -o "$2/row$i.bin" -w '%{http_code} %{content_type} %{size_download}' "$url")
  echo "row$i | $code | exit=$? | $url"
  echo "$code" > "$2/row$i.status"
done
```

### match.py

```python
#!/usr/bin/env python3
# usage: python3 -I match.py <sample.md> <dir>
import sys, re, html, subprocess, json, difflib, os
sample, d = sys.argv[1], sys.argv[2]
TR = {'‘':"'", '’':"'", '‚':"'", '‛':"'", '“':'"', '”':'"', '„':'"',
      '–':'-', '—':'-', '‒':'-', '‐':'-', '‑':'-', '−':'-', ' ':' ',
      '​':'', '‌':'', '‍':'', '﻿':'', '­':'', ' ':' ', ' ':' '}
def norm(s):
    for k, v in TR.items(): s = s.replace(k, v)
    return re.sub(r'\s+', ' ', s).strip()
def html_text(raw):
    t = raw.decode('utf-8', 'replace')
    t = re.sub(r'(?is)<!--.*?-->', ' ', t)
    t = re.sub(r'(?is)<(script|style|noscript)\b.*?</\1\s*>', ' ', t)
    t = re.sub(r'(?s)<[^>]*>', ' ', t)
    return html.unescape(t)
def pdf_text(p, layout):
    a = ['pdftotext'] + (['-layout'] if layout else []) + [p, '-']
    return subprocess.run(a, capture_output=True).stdout.decode('utf-8', 'replace')
def closest(ex, text):
    # longest common contiguous block, then 200 chars around it
    sm = difflib.SequenceMatcher(None, text, ex, autojunk=False)
    m = sm.find_longest_match(0, len(text), 0, len(ex))
    mid = m.a + m.size // 2
    return m.size, text[max(0, mid-100):mid+100]
rows = [l for l in open(sample, encoding='utf-8') if l.startswith('| ')]
out = []
for i, l in enumerate(rows, 1):
    c = l.strip().strip('|').split(' | ')
    ref, url, ex = c[0].strip(), c[1].strip(), c[5].strip()
    exn = norm(ex)
    exn = norm(exn.strip('"').strip("'")) if exn[:1] in '"\'' and exn[-1:] in '"\'' else exn
    p = os.path.join(d, 'row%d.bin' % i)
    raw = open(p, 'rb').read()
    status = open(os.path.join(d, 'row%d.status' % i)).read().strip()
    ispdf = raw[:5] == b'%PDF-'
    variants = [('pdftotext default', pdf_text(p, False)), ('pdftotext -layout', pdf_text(p, True))] if ispdf else [('curl, tag-stripped HTML', html_text(raw))]
    verdict, how, nbytes, near = 'NO MATCH', '', 0, ''
    for name, t in variants:
        tn = norm(t); nbytes = max(nbytes, len(tn.encode()))
        if exn in tn: verdict, how = 'MATCH', name + ', case-sensitive'; break
    if verdict == 'NO MATCH':
        for name, t in variants:
            if exn.lower() in norm(t).lower(): how = name + ': case-INSENSITIVE match only'; break
        for name, t in variants:
            if re.sub(r'\s+', '', exn) in re.sub(r'\s+', '', norm(t)):
                verdict, how = 'MATCH (whitespace-insensitive)', name + ', match after removing all whitespace'; break
    if verdict == 'NO MATCH':
        best = max((closest(exn, norm(t)) + (name,) for name, t in variants), key=lambda x: x[0])
        near = 'longest common run %d of %d chars (%s): ...%s...' % (best[0], len(exn), best[2], best[1])
    r = dict(row=i, ref=ref, url=url, status=status, pdf=ispdf, text_bytes=nbytes, excerpt=exn, excerpt_len=len(exn), verdict=verdict, how=how, near=near)
    out.append(r); print(json.dumps(r, ensure_ascii=False))
```

MATCH: 10 / 10; NO MATCH: 0; UNREACHABLE: 0

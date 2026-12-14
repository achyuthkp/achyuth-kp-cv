# Achyuth K P – CV files: how to modify them properly

Read this fully before touching anything. It is written for an agent that has **only these files** and no memory of the earlier session.

## 1. What exists

| File | Role |
|---|---|
| `Achyuth_KP_CV_Vue_Developer.html` | English CV – **source of truth** |
| `Achyuth_KP_CV_Developpeur_Vue.html` | French CV – **source of truth** |
| `Achyuth_KP_CV_Vue_Developer.pdf` | English CV, printed from the HTML (one A4 page) |
| `Achyuth_KP_CV_Developpeur_Vue.pdf` | French CV, printed from the HTML (one A4 page) |

- The owner wants **exactly these four deliverables** (this README is only a note for agents and is not presented to the owner). No Word (.docx), no combined FR+EN PDF, no zip. Do not recreate them unless asked.
- Each HTML is fully self-contained: the font (Carlito) and the photo are embedded as base64. No external files are needed.
- The PDFs are **never edited directly**. Change the HTML, then re-print it (section 4).
- Full history of the build (source material, ATS reviews, git-analysis handovers) is in the transcript: `/mnt/transcripts/2026-11-05-21-17-26-achyuth-cv-build-en-fr.txt`. Read it incrementally; it is large.

## 2. Hard rules from the owner (do not break)

1. **Both languages, every time.** Any content change goes into the EN *and* FR HTML. Reviewers usually comment on the EN page; the FR page must mirror it.
2. **One page per language.** Always verify the PDF page count is 1.
3. **Facts only from the owner or the existing CV.** Never invent metrics, tools, dates or claims. The owner has **no outcome metrics** (performance, bugs, users…) – do not add any and do not ask for any.
4. **Keep the owner's own wording** unless a comment asks for a change. Make the smallest edit that satisfies the comment.
5. **If a page overflows, trim Publications or Community first** – not the Profile, not the experience bullets. Do not shrink the text below the sizes in section 3 without telling the owner.
6. **If a review comment is ambiguous, ask one short question** (one `ask_user_input` or a single line) before editing. Example: a highlighted word that appears several times.
7. Keep the answer to the owner short: what changed, in both languages, and anything to confirm.
8. No first-person ("I") in the CV. No signals that work is "current" or "in progress" beyond what is already there (e.g. "Present" dates, "Since …").

## 3. Current state (last verified)

- Body text: **EN 10.0 pt**, **FR 9.5 pt** (FR is the tighter page – 9.5 pt is the largest that fits; EN would fit up to ~10.1 pt).
- Each PDF: 1 page, tagged, 7 links (tel, mailto, LinkedIn, 2 IEEE paper titles, Mozilla title + inline URL), no private-use characters.
- Header: Choisy-le-Roi (94) · phone · email · LinkedIn; languages line; "Available from February 2027".
- Sections: Profile · Skills (4 rows of chips) · Work Experience (Knowmore: K-Now role, K-Studio role; Wemblee internship) · Education · Publications · Community.
- The photo is a **placeholder** from an old CV; the owner will replace it (see section 7).

### Deliberately NOT in the CV (do not re-add without being asked)
- GitHub link (owner has no Vue portfolio yet).
- A description bullet under the Wemblee internship.
- A separate "25 components of the UI kit" bullet (it is in the Profile; the bullet was a pure repeat).
- The "JSP-to-SPA modernisation … nearly done" clause (too specific).
- The visible `ieeexplore.ieee.org/...` address lines under the two papers (removed for space; the paper titles are still clickable links).
- The TechnoSummit’13 row under Community (removed 2026-12-02 to fit the accessibility sentence added to the Profile).
- Anything saying a task is unfinished ("now building", "nearly done"). Marguerite (the former "app-launcher" bullet) is on the v16 dev branch, not yet released: describe it as built, never as in progress.

## 4. How to edit, fit and print (tested procedure)

### 4.1 Edit the text
Open the HTML in a text editor and change text between tags. Keep the tags and classes. The page structure:

- `<header class="band">` – name, role line, contact (`<address class="contact">`), `<p class="avail">`, `<img class="photo">`.
- `<main>` → `<section>`s. Experience: `<div class="company">` (company header `.top.co`) containing `<div class="job">` (role `.top`, dates `.d`, bullets `<ul class="b"><li>…</li></ul>`).
- Education rows: `.top.edu`. Publications: `<section class="pub">`. Community rows: `.top.edu.org`.
- Skills: `.srow` → `<h3>Label…</h3><ul class="chips"><li>Item…</li></ul>`.
- Wrap hyphenated names in `<span class="nw">…</span>` (K-Now, K-Studio, Front-End, Val-de-Marne, e-learning, Vue 3) so they never break across lines.
- Use typographic apostrophes/quotes (’ “ ”) in visible text. Use ASCII quotes only in HTML/CSS syntax.

### 4.2 The CSS has two layers – do not confuse them
The `<style>` block has a base layer, then a second layer that starts with exactly this line and overrides the base:

```
html,body { font-family:'Carlito',sans-serif; font-size:10.000pt; line-height:1.3 }
```

(`9.500pt` in the FR file.) **Every `pt` value from that line to `</style>` is scaled together.** To change the overall text size, scale *all* of those `pt` values by the same factor (use `rescale()` below). Never change one size by hand – it breaks proportions. `mm` values are layout spacing and are not scaled.

Known quirk (harmless, do not "fix" without re-checking the PDF): a few values read `.4.000pt` (`text-decoration-thickness`). Browsers ignore them and use the default underline thickness.

### 4.3 Fit check + size search + print + verify (copy-paste)
Requires Python with Playwright (Chromium) and `pdftotext`/`pdfinfo` (poppler). Edit `SRC`/`OUT` as needed.

```python
import re, subprocess, collections
from playwright.sync_api import sync_playwright

MARK = "html,body { font-family:'Carlito'"

def body_pt(html):
    return float(re.search(r"font-size:([\d.]+)pt", html[html.rindex(MARK):]).group(1))

def rescale(html, target_pt):
    """Scale every pt value in the second CSS layer so body text becomes target_pt."""
    f = target_pt / body_pt(html)
    i = html.rindex(MARK); head, tail = html[:i], html[i:]
    j = tail.index("</style>"); css, rest = tail[:j], tail[j:]
    css = re.sub(r'(\d+(?:\.\d+)?)pt', lambda m: f"{float(m.group(1))*f:.3f}pt", css)
    return head + css + rest

def render(html_path, pdf_path):
    with sync_playwright() as p:
        b = p.chromium.launch(); pg = b.new_page()
        pg.goto(f"file://{html_path}"); pg.wait_for_timeout(300)
        pg.pdf(path=pdf_path, format="A4", print_background=True,
               prefer_css_page_size=True, tagged=True, outline=True)   # tagged = accessible/ATS-friendly
        b.close()

def pages(pdf):
    return int(re.search(r"Pages:\s+(\d+)", subprocess.run(["pdfinfo", pdf], capture_output=True, text=True).stdout).group(1))

def largest_fit(html_path, start=10.2, floor=8.8, tmp="/tmp/_fit"):
    """Largest body size (step 0.05 pt) at which the CV is still ONE page."""
    base = open(html_path, encoding="utf-8").read(); t = start
    while t >= floor:
        open(f"{tmp}.html", "w", encoding="utf-8").write(rescale(base, t))
        render(f"{tmp}.html", f"{tmp}.pdf")
        if pages(f"{tmp}.pdf") == 1:
            return round(t, 2)
        t = round(t - 0.05, 2)

def text(pdf):
    return subprocess.run(["pdftotext", "-raw", pdf, "-"], capture_output=True, text=True).stdout
```

Typical edit loop:

1. Edit the EN and FR HTML.
2. `render(EN_HTML, EN_PDF)` and `render(FR_HTML, FR_PDF)`; `pages(...)` must be 1 for each.
3. If a page is 2, either cut text (preferred: Publications/Community) or run `largest_fit()` and, only if the result is acceptable (≥ 9.5 pt EN, ≥ 9.3 pt FR, and tell the owner), write `rescale(html, size)` back into the HTML.
4. Run the checks in section 5.

Do **not** use `page.pdf(width/height=…)` or add margins: the page is sized by `@page { size: A4; margin: 0 }`.

## 5. Verification checklist (run after every change)

```python
def verify(en_pdf, fr_pdf):
    from pypdf import PdfReader
    en, fr = text(en_pdf), text(fr_pdf)
    for name, pdf, t in (("EN", en_pdf, en), ("FR", fr_pdf, fr)):
        r = PdfReader(pdf)
        print(name,
              "pages:", len(r.pages),
              "| tagged:", "/StructTreeRoot" in r.trailer["/Root"],
              "| PUA chars:", sum(1 for c in t if 0xE000 <= ord(c) <= 0xF8FF),   # must be 0
              "| links:", sum(len(p.get("/Annots", [])) for p in r.pages))        # 7 today
    def nums(x):
        x = x.replace("\u202f", " ").replace("\u00a0", " ").replace("5,5", "5.5").replace("1,5", "1.5")
        return collections.Counter(re.findall(r"\d+(?:\.\d+)?", x))
    # Expected, intentional differences only: '33','7','10' (EN) vs '07','5','4' (FR: phone format, Bac +5/+4, "une dizaine")
    print("numbers only in EN:", dict(nums(en) - nums(fr)), "| only in FR:", dict(nums(fr) - nums(en)))
    # French: every ':' ';' must be preceded by a (non-breaking) space, except URLs and the English paper title M.A.T.R.I.X.:
    bad = [ln[max(0, m.start()-14):m.start()+3] for ln in fr.split("\n") for m in re.finditer(r"[:;]", ln)
           if (ln[m.start()-1] if m.start() else " ") not in (" ", "\u00a0", "\u202f")
           and not re.search(r"https?|mozilla\.|M\.A\.T\.R\.I\.X", ln)]
    print("FR colons/semicolons without a space before:", bad or "none")
```

Also check by eye/text: the new wording appears in both PDFs (`text(pdf)` contains it), bullets are in the intended order, and no new number or claim appeared that the owner did not provide.

## 6. Rules that keep the CV ATS- and accessibility-safe

- **Font:** Carlito (embedded TrueType). Do not switch to Inter or any font that produces private-use-area characters in text extraction.
- **Invisible separators:** skill chips look like pills, but each chip ends with `<span class="sep">, </span>` and each row label with `<span class="sep">: </span>` (`color:rgba(0,0,0,0.004); font-size:1px`). They make parsers read "Nuxt, Vue Router, Vite…" and "Front-End: Vue 3…". **Keep them.** Keep the last chip in a row without a comma.
- **Never put the only space inside a tiny `.sep` span** – extractors drop it. In French the non-breaking space before the colon sits *outside* the span: `Front-End&nbsp;<span class="sep">: </span>`.
- **Links:** keep phone as `tel:` (EN `+33 7 71 66 55 41`, FR `07 71 66 55 41`), email as `mailto:`, LinkedIn, the two IEEE paper titles, Mozilla. Visible underline on header links.
- **PDF:** always export with `tagged=True` (tagged PDF), `lang` comes from `<html lang="en|fr">`. Keep `alt` text on the photo.
- Single-column reading order must stay: header → Profile → Skills → Experience → Education → Publications → Community.

## 7. French-specific and content conventions

- French typography: non-breaking space (`&nbsp;`) before `:` `;` `?` `!`; narrow non-breaking space (`&#8239;`) before `%` (e.g. `55&#8239;%`). Decimal comma ("5,5", "1,5"). Dates "nov. 2022 – aujourd'hui" (typographic apostrophe in source).
- FR uses "Front-End" in job titles and lowercase "front-end" in sentences; "Bac +5 / Bac +4" after degrees; lowercase "hindi", "tamoul".
- The French text was written by the assistant; the owner's French is B1. Suggest a native proofread if the owner has not had one.
- Terminology that must stay consistent between EN and FR: K-Now, K-Studio, Knowmore, UI kit, connectors ("connecteurs"), "backup developer" = "développeur suppléant", "technical referent" = "référent technique".
- **Replacing the photo:** replace the base64 PNG in `<img class="photo" src="data:image/png;base64,…">` in *both* HTML files; keep the `alt` text and the circular crop (`object-fit: cover`, 27 mm). Re-print both PDFs.

### Facts and where they come from
- Numbers such as 31%, 55%, 69%, 97%, 980 files, 13 developers, 11 contributors, 25 components come from the owner's git analysis (snapshot taken late 2026). "About 85% of its code" for Marguerite comes from a git count on 2026-12-14 (115 of 123 Marguerite commits, ~85% of lines changed in Marguerite files, K-Now_Server). Keep them identical in EN and FR; do not recompute or "round" them. If the owner supplies new numbers, update both files.
- Dates and roles (owner-confirmed): Knowmore Nov 2017 – Present; K-Studio JavaScript Developer / Connector Engineer Nov 2017 – Nov 2022; Vue Front-End Developer – K-Now Nov 2022 – Present; parallel K-Studio backup developer / technical referent since 2023; Claude Code agentic use since Aug 2026; Wemblee (Puteaux) Sep 2016 – Mar 2017; EPITA M2 2015–2017; Sathyabama B.E. 2011–2015.
- Availability ("February 2027") and "Present" dates will age – ask the owner before changing.

## 8. Review-comment workflow (how requests arrive)

Requests usually come as `<claudeai_review_comments>` on the **English HTML**: a `selected_text` and a `request`. Rules:

- Change only the highlighted text unless the request clearly implies more (e.g. removing a dangling clause, fixing agreement). If you removed more than the highlight, say so in one line and offer to revert.
- If the highlight is a very common word, or "this part" could mean two things, ask before editing.
- Apply to EN, apply the equivalent to FR, rebuild both PDFs, run the checklist, then `present_files` the **four** deliverables (PDF EN, PDF FR, HTML EN, HTML FR) from `/mnt/user-data/outputs/`.

## 9. Do-nots (summary)

- Do not edit the PDFs directly, add margins, or change the `@page` rule.
- Do not scale some `pt` sizes but not others.
- Do not remove `.sep` spans, `.nw` wrappers, alt text or the `lang` attributes.
- Do not add outcome metrics, GitHub, new tools/claims, or "in progress" wording.
- Do not deliver Word files, a combined PDF or a zip unless explicitly asked.
- Do not leave EN and FR out of sync.

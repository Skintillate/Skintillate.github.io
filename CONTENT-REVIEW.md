# Content review checklist for Dr. Kiruthika

All treatment pages were drafted for the website and need your medical review before launch. Please read each page and mark any changes. To read the pages, open the files in `services/` or the live preview.

## For every treatment page, please check

- [ ] Every treatment, procedure and laser mentioned is actually offered at the clinic.
- [ ] Medical facts are correct: session numbers, intervals, downtime, how long results last.
- [ ] Nothing reads as a guarantee or a superlative, and nothing conflicts with NMC advertising guidelines.
- [ ] The FAQs reflect how you would answer patients.

Once a page is approved, set `last_reviewed:` in its front matter to the approval date.

## Pages and specific points to confirm

| Page | Points to confirm |
|---|---|
| Clinical Dermatology | The page mentions **confidential care for sexually transmitted infections** (part of DVL practice). Keep it or remove it? Also confirm patch testing and skin biopsy are done or arranged by the clinic. |
| Acne & Acne Scars | Confirm the focal TCA (CROSS) technique, subcision, microneedling and comedone extraction are offered. |
| Pigmentation & Melasma | Confirm oral tranexamic acid, HydraFacial and medi-facials. |
| Hair Loss (PRP & GFC) | Check the PRP and GFC session schedule (3–4 sessions a month apart). Hair transplant is described as **consultation only**. Is that correct? |
| Nail Disorders | Confirm ingrown toenail procedures are done at the clinic. Confirm nail fungal tests are sent out or done in the clinic. |
| Wart, Skin Tag & Mole Removal | The page says removal can often be done on the same day as the consultation. Is that correct? |
| Intralesional Injections | 5-fluorouracil for keloids is mentioned. Keep it? |
| Laser Treatments | Confirm stretch-mark and fine-line treatment with fractional CO₂. |
| Laser Hair Removal | Check the session counts (6–8, 4–6 weeks apart) and the pre-session instructions. |
| Chemical Peels | Confirm the peels listed (salicylic, glycolic, lactic, mandelic, Jessner's, TCA) and that HydraFacial is offered. |
| Anti-Ageing, Botox & Fillers | Confirm skin boosters, hyperhidrosis treatment, and filler areas (under-eye, cheeks, lips, chin, jawline). |

## Blog articles

The three articles in `blog/` were drafted for the website and need your review before they go live. Please check:

- [ ] The advice is medically correct and reflects how you would counsel patients (bathing and moisturiser advice, heel care, hair tests, antifungal treatment and prevention).
- [ ] **Dry skin:** the guidance on coconut oil, urea or lactic acid for heels, and the "when to see a doctor" list.
- [ ] **Hair fall:** the tests listed are ones you would order, and the description of PRP and GFC is acceptable. Is a hair pull test part of your routine?
- [ ] **Fungal infections:** the statement that infections have become harder to clear in India, the warning about steroid combination creams, and the treatment duration in the FAQ.
- [ ] Nothing reads as a guarantee or a superlative, and nothing conflicts with NMC advertising guidelines.

Once an article is approved, add `last_reviewed:` with the date to its front matter. The page then shows "Medically reviewed by Dr. Kiruthika S.".

## Other pages

- **Privacy policy** (`privacy.html`): drafted for the analytics set-up. Please read it, and have it checked by whoever advises the clinic on data-protection rules.
- **Doctor profile:** confirm the wording of qualifications and the registration number (TNMC 117795).
- **Home and clinic pages:** wording is adapted from the original carrd site. The line about care being "affordable" was removed to comply with the no-pricing rule.

## Photos to retake when convenient

- **Procedure room:** the chair is still in its plastic wrap. A fresh photo of the room in use, without patients, would look better.
- **Consultation room:** the current photo is small (408 px wide). A higher-resolution photo would help.
- **Optional:** a landscape photo of the clinic building and entrance from the road. It helps patients find the clinic and helps Google Maps.

## Tamil translations (hidden previews)

Two articles have a Tamil version: `ta/blog/dry-itchy-skin-in-winter.md` (dry skin) and `ta/blog/hair-fall-causes-and-tests.md` (hair fall). They are **hidden from search engines** (`noindex`, not in the sitemap or `llms.txt`, not linked from any page) and are reachable only by their direct addresses, `/ta/blog/dry-itchy-skin-in-winter/` and `/ta/blog/hair-fall-causes-and-tests/`. They do not say "Medically reviewed" yet.

Please read each against its English article and check:

- [ ] The Tamil says the same thing as the English, with nothing added, dropped or softened. Medical statements matter most: the diabetes foot warning, steroid creams, the eczema table and the "when to see a dermatologist" list.
- [ ] The mix of Tamil and English words (moisturiser, eczema, barrier, cleanser and so on) is how you would speak to patients, or whether more should be in Tamil.
- [ ] Your name in Tamil is spelled the way you want it ("Dr. கிருத்திகா").
- [ ] Wording flagged while preparing the pages, for you to decide:
  - **Dry skin article**
    - Shins, forearms, hands, elbows and heels are the English list. The Tamil says "முழங்கால்" (knee) where it means shins, and has no word for forearms.
    - Heel is written "குதிங்கால்". Is "குதிகால்" the spelling you want?
    - "Underactive thyroid" is "குறைவான thyroid", which could be read as "less thyroid".
    - The word "First" is left in English in the sentence about where dryness shows first.
    - The title, description, intro and "In short" points were not in the supplied text. They were translated for the page and need the same review.
  - **Hair fall article**
    - "வழுக்கைத்தலை" is used for "bald patches" (it means a bald head). Would "வழுக்கைத் திட்டுகள்" be better?
    - "தடவலாக முடி உதிர்வு" is used for patchy hair loss (alopecia areata). Is that the term you use?
    - "நீண்ட கால tests" says long-term tests, where the English says a long list of tests.
    - "தழும்புகள்" (scars) is used for a patchy scalp. Is that what you mean?
    - The "when to see a dermatologist" box opens with "…appointment புக் செய்யவும், ஒருவேளை:", where "ஒருவேளை" reads as "perhaps".
    - Small spelling slips: "பொதுவாகக் சரியாகிவிடும்" and "மெலிடல்".
    - Your name is written "Dr. Kiruthika" in English letters here, but "Dr. கிருத்திகா" in the dry-skin article. Please pick one.
    - The title, description, intro and "In short" points were translated for the page and need review.

When an article is approved, add `last_reviewed:` with the date to its front matter. To publish it, remove `noindex: true`, add the same `ref` as its English article (`blog-dry-skin-winter` or `blog-hair-fall`) so the two pages link to each other, and add the Tamil interface strings (`_data/i18n/ta.yml`).

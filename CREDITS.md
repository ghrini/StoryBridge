# CREDITS

_Draft. Still to be completed (reminiscence-therapy references and volunteer illustrators, with their permission, still to add)._

## Fonts
- **Chewy** by Squid Art Factory, Apache License 2.0, see `assets/fonts/LICENSE-Chewy.txt`. Bundled in `assets/fonts/`. Used for the book's titles; chosen by the student as the closest free match to the "children's book" lettering they wanted. Downloaded unmodified from Google's official font repository (https://github.com/google/fonts).
- **Arial** (Microsoft) for the book's story text, read from Windows' own font folder at run time and **not** bundled, because its license doesn't allow redistribution. On computers without Arial the PDF uses Helvetica, which looks the same.
- Earlier versions used Lora and Playfair Display; they were removed on 2026-11-21.
- **App screens** (not the book) use **Instrument Serif**, **Outfit**, **Pacifico** (the SmileCard name), and **Patrick Hand** (the handwriting in the logo), all SIL Open Font License, installed locally from the `@fontsource` npm packages, so the app needs no internet. They are the fonts of the student's SmileCard website redesign.

## SmileCard website and artwork
- `smilecard-site/` holds the student's redesign of the SmileCard website, exported from Claude Design (from a zip the student shared on 2026-11-22, updated from a newer zip on 2026-11-24). Claude added a "StoryBridge" item to its menus (`PageHero.dc.html`, `SmileCard Home v7.dc.html`), an `index.html` that opens the home page, the `StoryBridge.dc.html` page, and a colour layer over the header hills in those two menu files (2026-11-24); the rest is unchanged. Older home-page versions and screenshots from the zips were not copied.
- Its pages run on the design's own `support.js`, which loads React, ReactDOM, and Babel from unpkg.com, and they load fonts from Google Fonts and pictures and videos from SmileCard's Wix site (static.wixstatic.com, video.wixstatic.com), so they need internet.
- The SmileCard logo in the app (`SmileCardArt.jsx`) is copied from that redesign's code.
- **Cards, videos, and screenshots (2026-11-26):** the 3,188 cards, the two videos (Senior Loneliness presentation, a senior reading a card), the Jacob's Heart logo, and the two how-to screenshots all come from SmileCard's own Wix site, made by SmileCard volunteers and team. They are linked, not copied. The Jacob's Heart logo belongs to Jacob's Heart Children's Cancer Support Services.
- **Hills drawing** (`hero-hills.svg`, on the website and in the app): from the 2026-11-24 redesign. It carries an embedded Anthropic content credential saying Claude provided the file and may have created or changed it; the credential was kept. On 2026-11-28, at the student's request, the glowing sun circle was removed and the sky made a more vivid blue; the credential was left in, so it now reports that the file was changed after it was signed.
- **Mountain photo** (`hero-mountains.jpg`): used by the first redesign and removed on 2026-11-24. Its source and license were never confirmed, and it is still in earlier commits, so do not reuse it without checking.

## Models and services
- **Whisper** speech-recognition models (OpenAI), run locally through `faster-whisper` (SYSTRAN) using the `Systran/faster-whisper-small` CTranslate2 conversion. Licenses to verify and list here.
- **Google Gemini** (`gemini-3.5-flash`) drafts the storybook text when a key is configured. Used under Google's Gemini API terms.

## Research on reminiscence (background only; StoryBridge itself has not been evaluated for any health effect)
- Pinquart, M., & Forstmeier, S. (2012). Effects of reminiscence interventions on psychosocial outcomes: a meta-analysis. *Aging & Mental Health.* PubMed 22304736: https://pubmed.ncbi.nlm.nih.gov/22304736
- Bohlmeijer, E. T., Smit, F., & Cuijpers, P. (2003). Effects of reminiscence and life review on late-life depression: a meta-analysis. *International Journal of Geriatric Psychiatry, 18,* 1088–1094.
- Effects of reminiscence therapy on psychological outcome among older adults without obvious cognitive impairment: a systematic review and meta-analysis (2023). *Frontiers in Psychiatry.* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10098219/ (27 studies, 1,755 older adults).
- Summary used in the README: these reviews report small-to-moderate benefits for depressive symptoms, with differences between studies and uncertainty about how long the effects last. (Citations checked on 2026-10-24; effect sizes should be read in the original papers.)

## Demo content
- `fixtures/demo_story_gram.txt` and `fixtures/synthetic_story.txt` are **fictional** stories written by Claude (AI), read aloud by the stock Windows voice "Microsoft Zira Desktop". They are not real people.

## Libraries
- Backend: FastAPI, Starlette, Uvicorn, Pydantic, python-multipart, faster-whisper, CTranslate2, rapidfuzz, ReportLab, qrcode, Pillow, pypdfium2 (Apache-2.0 / BSD-3-Clause), httpx, pytest.
- Frontend: React, React DOM, Vite, @vitejs/plugin-react, Vitest.
- Tools: FFmpeg (Gyan.dev Windows build).
- Licenses for each still to be listed.

# ProofPath: Disaster Evidence Map

**See which recovery records may help, what needs checking, and what you choose to share.**

ProofPath is a browser prototype for reviewing a fictional disaster-recovery checklist against synthetic record descriptions. Its standout interaction makes a conflict visible for human review, scopes “not found” to the sample set, and lets the user inspect the exact summary before downloading.

## Try the demo

**Live demo:** [https://ananya6daitkar.github.io/Proofpath/](https://ananya6daitkar.github.io/Proofpath/)  
**Source repository:** [github.com/Ananya6Daitkar/Proofpath](https://github.com/Ananya6Daitkar/Proofpath)

Open [`index.html`](index.html), or serve this folder locally:

```sh
python3 -m http.server 4173
```

Then visit <http://localhost:4173>. The page is self-contained for GitHub Pages: its CSS, JavaScript, and decorative SVG are embedded in `index.html`.

## Demo flow

1. Review four checklist items in a fictional flood scenario.
2. Inspect synthetic filenames and supporting details.
3. See conflicting sample insurance dates marked **Needs review**.
4. See an unmatched item marked **Not found in this demo set**.
5. Select records, inspect the exact summary, and download it.

## Scope and privacy

The demo uses synthetic descriptions. It does not read real documents or folders, verify evidence, determine eligibility, submit claims, or provide emergency, legal, insurance, or claims advice. Added entries stay in browser memory and reset on refresh. The browser creates the download only after the preview; the app does not upload it. This prototype is not encrypted and has no implemented offline support.

## Source and tests

- [`PROJECT_STORY.md`](PROJECT_STORY.md) — full Devpost story.
- [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) — 25-second walkthrough script.
- [`DEVPOST_FIELDS.md`](DEVPOST_FIELDS.md) — Built With, tags, and final checklist.
- [`proofpath-code-for-change.zip`](proofpath-code-for-change.zip) — original source files, setup guide, and tests.

The included model checks run with Node.js using `node --test model.test.js` from the extracted source folder. The source archive was verified before upload.

## Project history and credits

The ProofPath name and concept appeared in earlier UGREEN project materials. The focused static prototype core is dated November 15, 2026, and its page shell was updated November 28, 2026. Codex AI assisted with implementation and writing. The demo uses no external dataset, third-party library, or external AI service. See the project story for limitations and provenance.

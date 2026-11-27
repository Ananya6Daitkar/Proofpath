# ProofPath: Disaster Evidence Map

**Tagline:** See which recovery records may help, what needs checking, and what you choose to share.

## Inspiration

After a disaster, paperwork can become another obstacle. People may be displaced, their records scattered, and recovery tasks unclear. FEMA guidance lists records that may help establish home ownership or occupancy. In Associated Press reporting on the Los Angeles wildfires, one survivor learned they needed more insurance documents after a lengthy call to FEMA and a visit to a recovery center. These examples do not prove ProofPath changes recovery outcomes, but they helped us focus on a practical question: how might someone review records they have gathered and see what still needs checking before preparing a summary? [FEMA guidance](https://www.fema.gov/print/pdf/node/636022) · [Associated Press report](https://apnews.com/article/3b1e96b21ce641918cf782b4216ea679)

## What it does

ProofPath is a browser-based prototype for reviewing a fictional flood-recovery checklist against a small set of synthetic record descriptions. The checklist covers proof of occupancy, insurance coverage dates, damage documentation, and temporary lodging.

For each item, the demo displays candidate records with sample filenames and supporting details. When two synthetic insurance entries show different coverage end dates, ProofPath marks the item **Needs review** and shows both details. When no sample record matches, it says **Not found in this demo set**—not that a record does not exist elsewhere.

The user selects records individually, previews the exact summary, and downloads it after review. Nothing is selected automatically or uploaded.

## How we built it

We built the prototype with HTML, CSS, and JavaScript. A small deterministic model groups synthetic records by checklist category and compares explicitly entered field values to flag a mismatch. The page displays the sample filename and detail beside each candidate, keeps added entries in browser memory, and constructs the downloadable summary in the browser after the preview step.

The prototype has no backend, database, OCR, external AI service, or third-party dataset. Initial records are fictional examples authored for the demo. The matching behavior is deliberately narrow: it demonstrates a review interaction, not automated document understanding.

## Challenges we ran into

The main challenge was making a possible match useful without implying that it is verified or sufficient evidence. A record can appear relevant while containing a different address, date, or context. We chose cautious status labels, showed the supporting sample detail, and scoped missing results to the demo bundle.

We also had to define what a missing result means. The demo only searches its fictional sample bundle. Finally, we worked to describe privacy and technical behavior precisely: the current page keeps added demo entries in memory, but this does not make it encrypted or production-ready.

## Accomplishments that we're proud of

We narrowed a broad document-assistance idea into one concrete flow that can be demonstrated: review a checklist, inspect a candidate, notice a conflict, choose what to include, and preview the summary.

The prototype includes candidate, conflict, missing-item, search/filter, selection, preview, and download behaviors. Four model checks cover candidate matching, conflict detection, a missing result, and adding a synthetic record. We are proud that the demo makes uncertainty and user choice visible instead of presenting an automated-sounding approval.

## What we learned

A useful result needs context: what was searched, which sample source supports a candidate, and what remains uncertain. Clear limits belong in the product experience, not only in fine print. We also learned to distinguish a working prototype from ideas that still need real document handling, accessibility review, and feedback from people involved in disaster recovery.

## What's next

Next, we want to test the workflow with more synthetic scenarios, including unreadable or ambiguous entries, and ask recovery navigators to review the language and flow. We would measure whether participants can find the sample source behind a candidate, explain why an item needs review, understand the scope of “not found,” and identify exactly what the summary would include. These would be usability checks, not proof of improved disaster outcomes.

Any future support for real documents would require careful evaluation of permissions, privacy, source references, and error handling before use with sensitive records.

## Limitation

The prototype uses manually authored synthetic descriptions. It does not read real documents, verify facts, determine eligibility, decide whether evidence is sufficient, or submit claims. It provides no emergency, legal, insurance, or claims advice. “Not found” applies only to this demo set. It has not been evaluated with disaster survivors or caseworkers. Do not enter personal or sensitive information.

## Credits and project history

The prototype uses plain HTML, CSS, and JavaScript, with no external datasets, third-party libraries, or external AI services. Codex AI assisted with implementation and drafting. The ProofPath name and concept appeared in earlier UGREEN project materials; the static prototype core is dated November 15, 2026, and its page shell was updated November 28. We will describe that history accurately in the submission.

**Team:** [Replace with the full name(s) of all contributors before submission.]

**Live demo:** [https://ananya6daitkar.github.io/Proofpath/](https://ananya6daitkar.github.io/Proofpath/)  
**Source repository:** [https://github.com/Ananya6Daitkar/Proofpath](https://github.com/Ananya6Daitkar/Proofpath)  
**Setup and downloadable source:** See [`README.md`](README.md) and [`proofpath-code-for-change.zip`](proofpath-code-for-change.zip).  
**Team:** [Replace with the full name(s) of all contributors before submitting.] This is project material, not a submitted Devpost entry.

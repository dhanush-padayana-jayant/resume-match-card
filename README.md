# Resume Match Card

One HTML file. Paste a job description and your resume text, see which of the job's keywords your resume has and which it is missing, and download a 1080x1080 score card.

- **Open `index.html`** in a browser. No server, no install.
- **Privacy:** everything runs in the page. Nothing is uploaded or stored. The share card shows only the score and counts, never resume text.

## How it scores
1. Pull keywords from the job description: known tools and phrases (Python, SQL, machine learning, Power BI...) plus other meaningful words, with plural forms merged and common filler words removed.
2. Weight them: tools and phrases count double, repeated words count more (capped at 3).
3. Take the 30 heaviest keywords. Score = weight of the ones found in your resume / total weight.

## Honest limits
- It is a **keyword overlap check**. It is not how any company's ATS actually ranks resumes, and it says nothing about how good a candidate is. The page and the card both say so.
- Only plain pasted text is supported. There is no PDF or Word upload.
- Synonyms are mostly not understood ("ML" does not match "machine learning"; "analyse" and "analyze" do).
- The tool and phrase lists in `index.html` (`TOOLS`, `PHRASES`) are a starting set. Add your field's terms to improve results.

## Checked
Identical text scores 100, unrelated text scores 0, a phrase needs its words together ("machine learning"), and a two-word phrase with one real word ("communication skills") matches "communication".

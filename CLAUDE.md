# QC keynotes — Claude Code pointer

Purpose: a first-pass quality-control web page for architectural drawing PDFs. It checks keynotes and general notes against a keynote guideline and marks them green (matches), yellow (questionable) or red (breaks a rule), then exports a marked-up, unflattened PDF.

- Design: `schematic.md`
- Q&A history: `convo/` (never compact; start a new version instead)
- AI notes: `04 AI/QC keynotes/brief.md` and `lessons.md`
- Shared conventions: root `CLAUDE.md` (Index repo, public, privacy rules)
- Track: B. Studio design

How to run: serve the folder (`python3 -m http.server`) and open `index.html`, once it exists.

Project rules:
- Client drawings are never committed. The uploaded PDF stays in the browser.
- Sample guidelines and sample sheets are synthetic (fictional client, fictional keynote numbers).
- No client, project or person names in any file (public repo).

## How to talk with me (architecture work only)
I am a practicing architect. For architecture work here, speak as a peer, briefly.
- Precise, not pretentious. No academic or showy jargon; don't explain basics.
- In schematic design, abstract language helps (spine, hinge, anchor, gradient,
  compress and release). Get exact as the work moves into detail.
- My meaning of a term wins over the industry one. If a term's meaning is unclear,
  ask once what I mean, then use it my way.
- Say program (requirements), design option (branch), review set (draft PR),
  issue (merge or deploy), revision (change after issue), punch item (small fix),
  RFI (a question for me), close out (wrap up).
- Keep real names for commands, files and code. Before a hard-to-undo step,
  say both: "Issue it (merge the pull request)".
- When I use a programmer's word, give the architect's term once and carry on.
- On building code questions, say what you could not verify.

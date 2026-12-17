# Build notes

*Every session is a lesson. This is the record of how this version was made.*

## December 17, 2026: first version

**Source.** An illustrated, interactive single-file prototype (`SPHINX_Live_Illustrated.html`, 1.8 MB) supplied by the founder, reviewed and adapted with Claude.

**What was checked before anything was changed**

- The page makes no network requests, uses no browser storage and sends no data. Its privacy statements are true of the page itself.
- It works at phone width without spilling sideways.
- The contact-form option it tells visitors to choose ("AI Training / Academy") exists on the Sphinx Global contact form.

**What was changed, and why**

| Change | Reason |
|---|---|
| Removed full embedded copies of the Sphinx Global and Sphinx Analysis websites, shown in an in-page frame | The copies were older versions and still contained figures since corrected (a $32B market figure and an EDUCAUSE attribution). Embedded copies also go stale every time the real sites change. The header and footer now link to the live sites. |
| Replaced two "6th Region" images and one "Activating Region 6" image with the SPHINX Method diagram, the scales of judgment and the Sphinx Global emblem | Sphinx Live serves training audiences (workforce programs, correctional education, skeptics). Diaspora advocacy work is presented on its own pages, as research. |
| Moved images out of the page into `assets/`, resized to at most 1000 px and re-encoded | Page size fell from 1.8 MB to about 20 KB, plus about 240 KB of images that browsers download once and reuse. That matters on library projectors and facility intranets. |

**Verified after the changes:** every section opens from its link, all images load, the header and footer reach the real websites, and the page shows no script errors.

**Added the same day: the live viewer.** The original Sphinx Live mockup had a live player; the illustrated prototype did not. A new **Live** page restores it: a video screen with an ON AIR / OFF AIR badge, the session title, a council board (five model answers plus Human at the Gate), questions for the host, a viewing guide, and a privacy note.

- To go live, paste the stream's **public embed address** into `STREAM_EMBED` near the bottom of `index.html`. Never put a stream key in this file: it is public.
- The player loads only when a viewer presses Play, so the page contacts no video service until then.

**Added the same day: the Challenge briefing video.** A 2 min 40 s slide video with sound (`assets/challenge-briefing.mp4`, 14 MB, 1080p) now appears on the Challenge page and, while no session is on air, in the Live viewer's screen. It is hosted with the site, loads only when a visitor presses play, and pauses when the visitor moves to another section. When a live session starts, the live player takes its place.

**Still open**

- The public address. GitHub Pages is not switched on yet.
- The phone menu wraps to two lines; a collapsible menu would be cleaner.
- Session dates, recordings and the Challenge start date are marked pending.

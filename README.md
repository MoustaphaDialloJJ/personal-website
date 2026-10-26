# Academic website scaffold

A local, responsive personal academic website for Moustapha Diallo. Plain HTML
and CSS; no framework, build step, JavaScript, external fonts, tracking, or
runtime dependencies. Open `index.html` directly in a browser. Both files can
also be served by any static HTTP server.

Nothing has been published, registered with a hosting provider, or deployed.
No Git remote was configured and nothing was pushed. The website is a new
sibling of `world-model/`.

## Content provenance

Biographical facts, paper titles and arXiv identifiers, coauthors, review status,
role, education, invited talk, interests, projects, and Fall 2027 application
plans come solely from the author-provided Tier 2 PDF. They were supplied by
the author, not independently verified here. The arXiv links use exactly the
supplied identifiers. No dates, contact details, affiliations, awards, or
project/GitHub links were inferred. Review status may need updating before
publication. The project descriptions make no additional claims about results.

## Every author TODO

- Replace `TODO: CV link` with a real link to the author's CV file; add the file
  if it will be hosted locally.
- Replace `TODO: Contact email` with the author's email and a real mailto link.
- Replace `TODO: Photo` with an author-supplied photo and suitable alternative
  text. Remove the placeholder plus sign.
- Replace `TODO: GitHub profile` with the author's actual GitHub profile URL.
- Replace the world-model coherence project's `TODO: Project GitHub URL` with
  the real repo URL after the author pushes it.
- Replace the length-generalization pilot's `TODO: Project GitHub URL` with
  the real repo URL after the author pushes it.

TODOs are visible, noninteractive text. They are not dead links or fake
contact details. No photo or CV asset is fabricated.

## Accessibility and layout

Semantic landmarks, a skip link, keyboard focus outlines, visible link text,
responsive layouts, system fonts, reduced-motion support, and print styles
are included. Desktop uses a sticky profile column; mobile uses one column.

## Verification limits

A static audit passed: one h1, unique IDs, valid navigation targets, the local
stylesheet, exactly the supplied arXiv links, six visible author TODOs, no
JavaScript, viewport metadata, and desktop/mobile CSS breakpoints.

Browser visual QA was unavailable: the sandbox denied binding a loopback HTTP
server (`PermissionError: [Errno 1] Operation not permitted`), and the in-app
browser security policy rejected a `file:` URL because only HTTP/HTTPS are
allowed. No workaround or deployment was used. Layout is implemented for
mobile and desktop but was not visually browser-verified here.

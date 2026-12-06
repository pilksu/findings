# AGENTS.md

## What This Is For

This project is a browser-based research-collation tool for design students.

Version 1 starts with a homepage of saved projects and the full storyboard flow:

1. Choose a project type
2. Choose connection types
3. Drop in research
4. View the connection map
5. Choose an output format
6. Export

Version 1 is complete when:

- Multiple projects can be created, named, switched, and retained after reload
- Pasted text and images can be added with sources
- The selected project's cards appear in a connection map
- Colour-based suggestions work in the browser
- Users can accept, reject, or add connections manually
- The cards output works

Other connection types and exports are required later stages:

- Texture, shape, and form: test separately, then add only those that work well enough
- Mood board
- Written report
- Mind map
- Audio

## Who Uses It

The primary user is a design student working on their own projects.

## Where It Runs

The app runs in a modern browser:

- Use one HTML file
- Use no installation or build process
- Use no backend
- Prefer plain HTML, CSS, and JavaScript
- Store project data locally in the browser where practical

## Visual and Workflow Reference

- Use `storyboard.jpg` for the six-step workflow.
- Use `design.png` as the overall visual reference: pale surfaces, thin borders, serif titles, restrained sans-serif labels, a left progress rail, and simple step navigation.
- Use the app palette: blue `#6C88C4` for primary actions and selection, raspberry `#C05780` for secondary accents and accepted links, and coral `#FF5768` for warnings and destructive actions.

## Projects and Research

- The app opens on a homepage listing every saved project.
- Project cards show the project name, project type, card count, and last-edited time, with Open and confirmed Delete actions plus a New project button.
- The homepage sorts projects by the most recent edit and preserves existing projects that have no saved edited time.
- Finishing at Export 06 / 06 returns the user to the homepage.
- Image cards include browser-only polygon cut-outs and colour-based background removal. The original image remains stored, and cut-outs persist with the card.
- Users can create, name, switch, edit, and retain multiple projects.
- Each project keeps its own cards, sources, and connections.
- Export data only from the selected project.
- Ask before deleting a project or deleting research items.
- Every image or text card retains a source link or title.
- When pasted from Safari, inspect copied web-image clipboard data for a real web address.
- If found, suggest it in an editable source field.
- If none is found, ask for the page link.
- Never invent a source or claim an image address identifies the creator.

## Connections

- Colour suggestions are built in the browser and must stay local.
- Images and image analysis stay in the browser and must not be sent to external services.
- The connection map supports Fit, zoom, panning, draggable cards, saved card positions, clickable loose curves, strongest-suggestion limiting, and removed-link restoration.
- Explain why each colour, and later visual characteristic, suggests a connection.
- Users can accept or reject suggestions and add or remove connections manually.
- Test texture, shape, and form separately before building each one.
- Add only a tested connection type that works well enough; for each type that does not, explain why and ask what to do.

## Export Stages

Built export stages:

1. Physical cards — A4 print layout, selected-project data only, and on-screen preview
2. Mood board — A4 collage layout, source numbering, extracted colour column, cut-outs, and on-screen preview
3. Written report — A4 report with project details, connection groups, card sources, shared colours, and a numbered source list

Later export stages, in this order:

4. Mind map
5. Audio

Export rules:

- Keep cards, mood boards, and mind maps based only on the selected project's data.
- Physical card and mood-board exports preserve source information.
- A written report arranges the user's own notes and sources without generating new text.
- A mind map represents only the selected project's cards and accepted or manual connections.
- Do not start an export stage until the previous stage works.

### Audio

- Before the full audio export, run a small Safari test that converts one sentence into a downloadable audio file.
- Only run a browser-based speech model locally.
- Never send research text to an external speech service.
- If the Safari test succeeds, build the downloadable audio export.
- If it fails, explain why and ask what to do; recording the user's own voice may be offered as a backup.

## Development Rules

- Build and verify one feature at a time.
- Explain every change in plain English.
- Ask before deleting or installing anything.
- Never change or override git author details.
- Test project isolation, reload persistence, Safari clipboard sources, local image processing, and every export independently.
- Keep changes small and focused.

## What Done Means

Core version 1 status:

- Built: homepage and project switching, project timestamps, text and image cards, required sources, local persistence, colour suggestions, manual and accepted connections, card cut-outs, the interactive connection map, physical-card export, mood-board export, and on-screen export previews.
- Still to verify or build: mind map and audio, in that order.

The connection types that pass separate testing and the remaining required exports are later stages. They do not need to block the existing built work, but none should be treated as complete until individually built and tested.

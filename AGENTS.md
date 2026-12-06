# AGENTS.md

## What This Is For

This project is a browser-based research collation tool for design students.

Version 1 lets a user:

- Create, name, and switch between design projects
- Add images and pasted text
- Record a source as a link or title
- View a project’s research as cards
- Manually connect related cards
- Retain projects, items, sources, and connections after browser reload

Exports are required later, in this order:

1. Cards
2. Written report
3. Mind map
4. Audio

## Who Uses It

The primary user is a design student working on their own design projects.

## Where It Runs

The app runs in a modern browser:

- Use one HTML file
- Use no installation or build process
- Use no backend
- Prefer plain HTML, CSS, and JavaScript
- Store project data locally in the browser where practical
- Avoid accounts and external services unless a feature explicitly requires them

## Rules

### Development

- Build and verify one feature at a time
- Explain every change in plain English
- Ask before deleting or installing anything
- Ask before deleting a project
- Never change or override the user's git author details
- Do not begin the next export until the previous export works
- Keep data export and recovery in mind

### Projects and Research Data

- Users must be able to create, name, and switch projects
- Each project must keep its own cards, sources, and links
- Project data must remain available after browser reload
- Every image or text note must retain a source
- Sources may be links or titles
- Users must be able to view, edit, and remove items
- Card relationships must be manually created and reversible
- Do not silently discard source information
- Keep original notes separate from arranged or exported content
- Deleting a project requires explicit confirmation

### Cards

- Make cards readable and easy to compare
- Keep sources visible or easy to inspect
- The core prototype must support:
  - Creating, naming, and switching projects
  - Adding an image or pasted text
  - Adding a source link or title
  - Viewing project items together
  - Manually linking related cards
  - Retaining projects and connections after browser reload

### Card Export

- Export cards from only the selected project
- Preserve source information
- Preserve applicable card relationships
- Do not require the original app to open the export

### Written Report Export

- Arrange only the selected project's own notes and sources
- Do not generate new report text
- Preserve source links or titles
- Keep the arrangement independently readable and saveable

### Mind Map Export

- Represent only the selected project's cards and relationships
- Retain links to source information
- Ensure the mind map matches the current project data
- Do not require the original app to open the export

### Audio Export

- Run a speech model in the browser
- Never send research text to an external speech service
- Downloading the library and model is allowed only for this feature
- Generate audio only from the selected project's report or arrangement
- Clearly explain privacy and browser compatibility
- Produce and download an audio file
- Do not include API keys
- Provide a fallback if the browser cannot run local speech

Before building the full audio export:

- Create a small test in Safari
- Turn one sentence into a downloadable audio file
- If it does not work, explain why and ask what to do
- Recording the user's own voice is a possible backup

### Quality

- Test project creation, naming, switching, and reload behavior
- Test that one project's cards, sources, and links remain separate
- Test that exports contain only the selected project
- Test with images and pasted text
- Test links and titles
- Test browser storage
- Test every export in a browser
- Keep changes small and focused
- Fix core usability before expanding features

## What Done Means

### Version 1 Core Definition

Version 1 is done when:

- The user can create, name, and switch between design projects
- The user can add an image or pasted text
- The user can enter a source link or title
- All items from the selected project appear together as cards
- The user can manually connect related cards
- Projects, items, sources, and connections remain available after reload
- Each project is isolated from every other project
- The prototype is usable for multiple design research projects

The card, written report, mind map, and audio exports are required later stages, not conditions for calling the core prototype complete.

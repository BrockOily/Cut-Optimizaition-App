# Cut Optimization

A standalone browser application for planning one-dimensional cuts across several stock lengths. The app creates a visual cutting plan and a printable report. It is delivered as a single HTML file with embedded CSS and JavaScript; no server, build step, or external dependency is required.

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [Profiles](#profiles)
- [Entering stock and piece data](#entering-stock-and-piece-data)
- [Cutting settings](#cutting-settings)
- [Pasting from Excel](#pasting-from-excel)
- [Optimization approach](#optimization-approach)
- [Saving and clearing data](#saving-and-clearing-data)
- [PDF and printing](#pdf-and-printing)
- [Known limitations](#known-limitations)
- [Technical overview](#technical-overview)

## Features

- Independent profile tabs, each with its own stock, pieces, cutting settings, and result.
- Shared project number, project name, phase, and designer fields across all profiles.
- Multiple stock lengths and optional stock quantity limits within a profile.
- Configurable saw kerf, start/end trim, and display unit.
- Paste tab-separated data copied from Excel.
- Visual cutting layouts with colors, offcuts, and material utilization.
- Reports for stock used, pieces cut, and pieces that could not be placed.
- Save profile inputs and project details in the current browser's local storage.
- Print all profiles together, with each profile starting on its own page.

## Getting started

1. Download or clone the repository.
2. Open the HTML file in a modern browser such as Chrome, Edge, Firefox, or Safari.
3. Enter project details in the project information block.
4. Create or select a profile tab, then enter stock, pieces, and cutting settings.
5. Select **Calculate** to optimize every profile.

The app runs entirely in the browser. No local server is required. Some browsers restrict `localStorage` for pages opened directly from `file://`. If saving inputs does not work, open the file through a local web server or review the browser's local-file storage settings.

## Profiles

Profile tabs appear inside the bordered workspace containing **Stock lengths** and **Pieces to cut**. The project information block sits above this workspace.

- Each tab has a number, starting at `1`; tabs are renumbered when one is removed.
- Select **+** to add a profile. Its stock, pieces, and cutting settings are independent of the other profiles.
- Select the small **×** on a tab to remove it. At least one profile always remains.
- Project number, project name, phase, and designer are shared and stay the same when switching tabs.
- **Calculate** processes all profiles. **Export to PDF** also recalculates all profiles and prints them together, with a page break between profiles.

## Entering stock and piece data

### Stock lengths

Each row represents one available stock length:

| Field | Description |
| --- | --- |
| Name | The profile or stock name. It is entered in the first stock row and shared by every other stock row in that profile. |
| Count | Available quantity for this length. Leave blank for unlimited supply; `0` means none available. |
| Length | Nominal length of each bar. |
| Colour | Entered in the first stock row and shared by all stock rows in that profile. |

Only **Count** and **Length** can be changed on stock rows after the first row. The initial profile contains one stock row named `Bar`, with a length of `6000` and unlimited supply. Start/end trim is subtracted once from each nominal bar to calculate its usable length.

### Pieces to cut

Each row represents a piece type:

| Field | Description |
| --- | --- |
| Name | Piece name or code. |
| Count | Required quantity. Blank means one piece; `0` means no pieces for that row. |
| Length | Length of each piece. |

Four blank piece rows are shown when a profile has no saved pieces. Select **+ Add piece** to add more. Rows without a positive length are ignored.

## Cutting settings

- **Saw kerf (blade width):** material removed by the blade. The calculation includes kerf between consecutive pieces and does not add an extra cut after the final piece on a bar.
- **Start/end trim:** length subtracted from every nominal stock bar before pieces are assigned.
- **Unit:** unit displayed in the report, for example `mm`.
- **Search effort:** number of attempts in the first search phase. Higher values may increase calculation time; the input is capped at 5000.

Use the same unit for stock lengths, piece lengths, trim, and kerf.

## Pasting from Excel

Copy cells from Excel and paste them into the first applicable input cell. Use these column orders:

- Pieces: `Name`, `Count`, `Length`.
- Stock: `Name`, `Count`, `Length`, and optionally `Colour`.

For stock data, the first row sets the shared name and colour; later rows supply their own count and length. A header row may be included; the app attempts to detect and skip it. Trailing blank rows are ignored.

## Optimization approach

The app uses a heuristic for the one-dimensional cutting-stock problem:

1. A fast packing pass places pieces on stock bars and chooses a suitable available stock length for each bar.
2. It varies piece order with a pseudo-random generator seeded from the input. Identical inputs therefore produce repeatable results.
3. For up to 14 distinct combinations of piece name and length, it enumerates possible cutting patterns and combines repeated patterns to cover demand.
4. Candidate results are ranked by fewest unplaced pieces, least total stock length, fewest bars, and fewest distinct layouts.

Pieces longer than the largest usable stock length are reported and excluded from optimization. Pieces that cannot be placed because of limited stock are listed in that profile's report.

## Saving and clearing data

**Save inputs** stores all profile data and the shared project details in the current browser's `localStorage` under the key `cutopt`. On a later visit, the app attempts to restore them automatically.

Storage is specific to the browser and origin used to open the HTML file. Another browser, browser profile, or device has separate storage. **Clear all** resets the active profile's stock, pieces, settings, and report; it leaves other profiles and saved browser data intact. The **Remove all stored data** link in the header deletes `cutopt` from the current browser storage and reloads the page.

## PDF and printing

Select **Export to PDF** in a report. The app recalculates all profiles, then opens the browser's print dialog. Choose **Save as PDF** or a printer. Each profile is printed on a separate page. Input controls, tabs, and project form fields are hidden in print mode; shared project details are included in each profile report.

## Known limitations

- The optimizer is heuristic and does not guarantee a mathematically optimal solution.
- Pattern enumeration is skipped when there are more than 14 unique piece-name/length combinations. If the number of generated patterns exceeds the internal limit, the app falls back to the faster search phase.
- Pattern search has an internal time limit, so results depend on search effort and input complexity.
- Pieces with the same length but different names are treated as separate types and are not automatically combined.
- Offcuts are shown in each report but are not saved as reusable stock for future jobs.
- The app does not model profile orientation, visible faces, clamping allowance, machine-specific restrictions, material defects, or other production constraints unless they are represented in the entered lengths.
- Review the cutting plan and settings before using it as a production instruction.

## Technical overview

- **HTML:** page structure and forms.
- **CSS:** screen, tab, and print styling.
- **JavaScript:** profile state, input handling, optimization, reporting, Excel paste handling, printing, and browser storage.
- **No external dependencies:** no framework, package manager, or backend is required.

The optimizer and profile management are in the HTML file's `<script>` section. Storage, initialization, tab behavior, and print rules are included in the same file.

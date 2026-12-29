# MTG Mana Vault

[Open Mana Vault](https://vallesedgar.github.io/mtg/) · [Import a desktop backup](https://vallesedgar.github.io/mtg/#import)

This is the browser build of Mana Vault. It uses the desktop React screens and deck rules with IndexedDB storage. Your personal collection starts empty. Browser edits stay in this profile and clearing site data removes them.

## Jason’s cards

[Open Jason’s collection](https://vallesedgar.github.io/mtg/?vault=jason) or [download the CSV](./jason-cards.csv). This is a snapshot of the owned cards in [Jason’s public Card Binder](https://gutelfuldead.github.io/mtg/) from December 28, 2026. It contains 19,756 copies across 9,546 printings, including 774 foils. Decks and proxy marks are excluded. Card metadata comes from [Scryfall](https://scryfall.com/docs/api/bulk-data).

The first visit loads `jason-cards.json.gz` into a separate browser database. Subsequent visits preserve local edits. Use **My collection** to return to your own inventory. Neither collection syncs to the original binder.

## Bring your collection

1. On your PC, open Mana Vault and choose **Your Collection → Export → Download Mana Vault JSON**.
2. On this site select **Import Mana Vault**, choose that file, check the copy and deck counts and click **Load collection**. This replaces your browser data.
3. Choose **Save backup** on the Collection page before changing devices or importing a new snapshot. Keep backup files private.

The backup includes regular, foil and proxy inventory, prices, decks with sideboards and reservations, value history, set information, cached Commander rules and saved builds. Changes in the browser are independent of your PC. This site does not send the backup to GitHub.

## Features

- Search and filter the collection, view details, add Scryfall printings, remove copies and export CSV files.
- Open Deck Forge to create and edit decks, assign commanders, manage locks and sideboards, review legality and simulate hands.
- Use Commander Lab, Bracket Check, local Deck Checker reports, Insights, Graph Lab, Sets and Duplicates. Refresh Commander rules when stale. Scryfall searches, card art and rules updates require internet access.
- Use the desktop application for the AI assistant, camera scanning, AI explanations, external deck checks, public share links, and the Java opponent. Matchup Lab and Deck Assistant link to the desktop application on localhost.

## Hosting

GitHub Pages serves the root of the `gh-pages` branch. The compiled files are `index.html`, `vault.js` and `vault.css`. The development workspace builds these files with `npm run build:pages` in `vault-app`. The desktop source, private database and credentials stay outside this public repository.

The [original Card Binder](./binder.html) forked from [gutelfuldead/mtg](https://github.com/gutelfuldead/mtg) remains available for earlier JSON files and ManaBox CSV imports. See [its documentation](./BINDER.md). Its storage and optional public GitHub sync are separate from Mana Vault.

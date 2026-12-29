# MTG Mana Vault

[Open Mana Vault](https://vallesedgar.github.io/mtg/) · [Import a desktop backup](https://vallesedgar.github.io/mtg/#import)

This browser build of Mana Vault uses the desktop React screens and deck rules with IndexedDB storage. Browser edits stay in this profile and clearing site data removes them.

## Collection and Deck Forge

The main collection includes 19,756 cards across 9,546 printings, including 774 foils, from [Jason’s public Card Binder](https://gutelfuldead.github.io/mtg/) as of December 28, 2026. [Download the original inventory CSV](./jason-cards.csv). Card metadata comes from [Scryfall](https://scryfall.com/docs/api/bulk-data).

[Deck Forge](https://vallesedgar.github.io/mtg/#/forge) opens on **All decks**. The 90 imported lists reference 5,949 owned copies by exact printing and finish. Choose **Commander** for 29 preconstructed decks and five custom builds. See the [commander selections and deck notes](./COMMANDERS.md) for the three unfinished lists, display cards and color identity checks.

On an existing installation, a one-time update fills empty commander slots on unchanged imported decks when the selected cards are still owned and in the main deck. It preserves manual choices, locked decks and deletions.

The first visit merges the snapshot into any existing browser inventory once, preserving personal deck links and local edits. This does not sync changes to the original binder or desktop database.

## Bring your collection

1. On your PC, open Mana Vault and choose **Your Collection → Export → Download Mana Vault JSON**.
2. On this site select **Import Mana Vault**, choose that file, check the copy and deck counts and click **Load collection**. This replaces your browser data.
3. Choose **Save backup** on the Collection page before changing devices or importing a new snapshot. Keep backup files private.

The backup includes regular, foil and proxy inventory, prices, decks with sideboards and reservations, value history, set information, cached Commander rules and saved builds. Changes in the browser are independent of your PC. This site does not send the backup to GitHub.

## Features

- Search and filter the collection, view details, add Scryfall printings, remove copies and export CSV files.
- Open Deck Forge to create and edit decks, assign commanders, manage locks and sideboards, review legality and simulate hands.
- Open [Deck Assistant](https://vallesedgar.github.io/mtg/#/assistant) to browse your decks in four views, check card fit, find alternatives in your collection, playtest hands and export lists. Scoring and suggestions run in the browser. AI chat and deck generation are excluded.
- Use Bracket Check, local Deck Checker reports, Insights, Graph Lab, Sets and Duplicates. Scryfall searches and card art require internet access.

## Hosting

GitHub Pages serves the root of the `gh-pages` branch. The compiled files are `index.html`, `vault.js` and `vault.css`. The development workspace builds these files with `npm run build:pages` in `vault-app`. The desktop source, private database and credentials stay outside this public repository.

The [original Card Binder](./binder.html) forked from [gutelfuldead/mtg](https://github.com/gutelfuldead/mtg) remains available for earlier JSON files and ManaBox CSV imports. See [its documentation](./BINDER.md). Its storage and optional public GitHub sync are separate from Mana Vault.

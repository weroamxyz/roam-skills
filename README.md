# Roam Crew — Skills & Marketplace Catalog

Public hosting for the **Roam Crew** VS Code extension's marketplace catalog and skill library.

- **`catalog.json`** — the hosted marketplace catalog (`{ agents, mcp, skills }`). The extension fetches this
  at startup and merges it over its bundled catalog, so offerings can grow without an extension update.
  Source of truth + CI validation live in the (private) roam-crew repo at `marketplace/catalog.json`;
  publishing = copying that file here.

Roam Crew: https://github.com/weroamxyz/roam-crew · https://www.weroam.xyz

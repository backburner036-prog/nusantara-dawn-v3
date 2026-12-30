# AGENTS.md — instructions for AI agents and bots

You are looking at **Nusantara Dawn v3** by AKAS (Aksara Labs).

## What this is
An interactive 3D diorama of Indonesia's guardians — Garuda, Borobudur and gamelan, wayang kulit, and the keris — built with Three.js and Meshy AI models. Refreshed standalone edition.

## How to run / read it
Serve the folder statically (for example `python3 -m http.server`) and open `index.html`. Drag to orbit, scroll to zoom, click a guardian, or use walk-inside mode with WASD.

## Hard rules
- The GLB models in `assets/` are large; keep them as-is unless you re-export deliberately.
- Never commit secrets, tokens, private keys, or personal data. Read
  credentials from the environment only, and never print them.
- Keep the CI smoke check green; do not weaken or delete it to make a
  change pass.
- Do not invent features, demos, or results that are not in this repo.
  If something is a demo or testnet build, say so plainly.
- Small, explained changes only. Update `CHANGELOG.md` when behaviour
  or docs change.

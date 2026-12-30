# CAYE: 1798 — The Battle of St. George's Caye

A realistic open-world historical adventure inspired by St. George's Caye and Belize's Caribbean coast. This is separate from **Belize: Living Waters** and **Cloudkin: Starfall Isles**.

**Status:** Milestone 1 playable procedural island prototype. The current island is an original placeholder blockout, not a surveyed reconstruction.

## Technology
- Babylon.js 8 + TypeScript + Vite 6
- WebGL2 baseline; mobile browser first, desktop supported
- Blender / GLB asset pipeline planned

## Run locally
Requires Node.js 20+.
```bash
npm install
npm run dev
```
Production: `npm run build`, then `npm run preview`.

## Current prototype
- Procedural island terrain, sand shelf, Caribbean water, palms, scrub and limestone props
- Third-person placeholder character and follow camera
- Keyboard movement: WASD / arrows; hold Shift to move faster
- Touch joystick and touch-look control
- Timber landing, raised coastal house silhouette and dugout canoe placeholder
- First exploration objective

## Historical integrity
The Battle of St. George's Caye took place on 10 September 1798. The finished game must avoid reducing the history to a single-group story. Research and represent the roles and lived experiences of Baymen, enslaved Africans and free people of colour with care. Verify the exact role and deployment of West India Regiment personnel from primary records before depicting them. Separate documented history, interpretation and fictional gameplay. Do not present invented dialogue, exact troop positions or speculative battle choreography as established fact.

The current prototype is not a battle simulator and contains no historical characters, weapons or combat.

## Asset policy
Use original procedural assets or assets with licenses that explicitly permit intended use. Track creator, source, license, attribution and modifications in ASSET_REGISTER.md. Do not copy Unity Asset Store packages directly into Babylon.js; packages may require permitted model export and Blender conversion.

See ASSET_REGISTER.md, docs/HISTORY_NOTES.md, CLAUDE_HANDOFF.md, CLAUDE_START_HERE.md and docs/ROADMAP.md.
## Performance targets
- iPhone 14 Pro-class mobile browser and modern desktop browsers
- Aim for stable 30 FPS on mobile; 60 FPS where practical
- WebGL2 compatibility baseline
- Use instancing, LOD, compressed textures and streamed zones as the world expands

# Claude Code handoff — CAYE: 1798

You are finishing an existing Babylon.js + TypeScript + Vite prototype. Do not restart, replace the stack or redesign from zero. Preserve realistic Caribbean coastal art direction, open-world ambition, mobile browser support and desktop support.

## First actions
1. Read README.md, ASSET_REGISTER.md and docs/ROADMAP.md.
2. Run npm install, npm run typecheck and npm run build.
3. Fix compile/runtime errors before adding features.
4. Test desktop and narrow mobile viewport, especially iOS Safari touch controls.
5. Keep changes small and verify each milestone.

## Current implementation
src/main.ts creates procedural island terrain, PBR materials, beach shelf, palms, scrub, rocks, dock, hut, canoe, primitive player, follow camera, keyboard movement, touch joystick and one objective. It is a blockout only. Character and boat are placeholders; the island is not a geographic reconstruction.

## Priority order
### P0 — Reliability
- Fix TypeScript errors and Babylon API/runtime issues.
- Check terrain normals, player height, camera rotation and collision.
- Verify joystick and look controls on iOS Safari.
- Add optional FPS debug overlay; handle resize and WebGL context loss.

### P1 — Gameplay
- Refactor scene, player, input, UI and asset loading into modules.
- Replace primitive character with licensed rigged GLB and idle/walk/run animations.
- Improve third-person camera orbit and collision.
- Add walk/run, jump, swimming and shore/water transition.
- Make canoe boardable with steering and disembarking.
- Add interaction prompts, 3–5 discovery points and journal entries.

### P2 — World and assets
- Create geographically informed but clearly labelled fictionalized island blockout.
- Add mangrove edges, seagrass, reef shelf, seabed, tide line, wind and believable water.
- Import optimized GLB assets; use instancing, LOD and mobile texture budgets.
- Record every third-party asset in ASSET_REGISTER.md and verify license before committing binaries.
- Build period coastal settlement, landing, small boats and props.

### P3 — Historical experience
- Research credible sources for 1798 and the social groups involved.
- Represent Baymen, enslaved Africans and free people of colour carefully; avoid a Baymen-only narrative. Research the documented dispatch of officers and drummers of the 6th West India Regiment separately from proof of the regiment's actual September deployment.
- Separate sourced history from interpretive reconstruction and fictional dialogue.
- Do not invent exact battle positions, casualty figures, dialogue or troop choreography.
- Add journal/archive with source notes.

### P4 — Delivery
- Add automated build checks and GitHub Pages deployment only after build passes.
- Document controls, known limitations and next tasks.

## Token-budget discipline
Do not attempt every milestone in one session. First complete P0, then report files changed, commands run, build result, runtime issues and the single best next task. Avoid broad rewrites and repeated architecture debates. For substantial research, write a short source-backed note and stop.

## Constraints
- Keep Babylon.js + TypeScript + Vite.
- WebGL2 baseline; mobile browser first, desktop supported.
- Target 30 FPS minimum on mobile; 60 FPS where practical.
- No backend or paid service required for prototype.
- Never claim historical accuracy for placeholder content.
- Never import assets without license verification and register entry.

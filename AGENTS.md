# Keyfob 3D Generator

Vite and React Three Fiber app that turns text into a printable STL. Static
site, no backend.

- `npm run dev` starts the dev server. Run `npm run build` before finishing;
  there are no tests, linter or CI.
- `src/Keyfob.jsx` selects a style from `src/variants/`. `src/exportStl.js`
  exports the rendered group, so anything added to that group ends up in the
  print.
- All dimensions are millimetres. Keep parts overlapping and the underside flat
  so the result prints in one piece.
- After a geometry change, check in a browser that both styles render and
  export an STL.
- Import the font from `src/assets/helvetiker_bold.typeface.json`; `three` no
  longer ships it.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.

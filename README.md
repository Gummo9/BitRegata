# BitRegataStart

`BitRegataStart` is a lightweight start-line briefing tool for regatta race officers.

It focuses on:
- RC (Race Committee) -> Pin start line bearing
- Wind-only line vs compensated line
- Wind / current / wave visual schematic (no map)
- Mark 1 bearings and Rule 3 correction (numeric output)
- Estimated time to Mark 1 (fleet level factor + advanced multiplier + wave factor)

The whole app is a single file, `index.html`, with no external dependencies.
It works on phones: one column, the diagram and main values right after the
basic inputs, and the advanced settings collapsed.

## Run Locally

Open `index.html` in a browser.

## Publish on GitHub Pages

1. Create a GitHub repository (for example: `bitregatastart`)
2. Upload `index.html` and `README.md` to the repository root
3. In GitHub go to `Settings` -> `Pages`
4. Set:
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
5. Save

Your app will be available at:

`https://YOUR_USERNAME.github.io/bitregatastart/`

## Notes

- All bearings are true (0-359)
- TWD is entered as wind direction **from**
- Wind measurement mode:
  - **RC anchored** (default): TWD/TWS are the wind over the ground
  - **Drifting boat**: TWD/TWS are measured on a boat carried by the current; the ground wind is measured wind + current
- Current Set is entered as direction **to** (where current flows)
- Wave Direction is entered as direction **from** (where waves come from)
- Upwind heading (center -> Mark 1) is the ground TWD; the wind-only line is TWD-90 (RC -> Pin), with RC at the starboard end looking at Mark 1
- Adjusted sailing wind = ground wind **minus** current (the wind felt by boats on the water)
- Total start-line correction is computed as **current correction + wave correction**
- The diagram is schematic (not chart scale)
- RC = Race Committee (formerly CB / Committee Boat)
- `Bearing from RC corrected` is the bearing to follow from RC to lay Mark 1: center-line bearing minus the Rule 3 parallax correction
- `Mark 1 Time Multiplier` affects only estimated time to Mark 1 (it does not move Mark 1)
- Inputs and advanced settings are saved in the browser (`localStorage`) and restored on reopening; `Reset Defaults` clears them but keeps the language

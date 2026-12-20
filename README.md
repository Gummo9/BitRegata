# BitRegataStart

`BitRegataStart` is a lightweight start-line briefing tool for regatta race officers.

It focuses on:
- RC (Race Committee) -> Pin start line bearing
- Wind-only line vs compensated line
- Wind / current / wave visual schematic (no map)
- Mark 1 bearings and Rule 3 correction (numeric output)
- Estimated time to Mark 1 (fleet level factor + advanced multiplier + wave factor)
- A view for each role (RC, Pin, Mark 1) with its own oriented schematic
- Point displacement: how many metres to move a point for a given rotation, and the reverse

The whole app is a single file, `index.html`, with no external dependencies.

## Using it on a phone

The app is mobile first: one column and a tab bar at the bottom with three pages.
Data, the active page and the open/closed sections are kept when the app is closed and reopened.

### Line

1. Choose who you are: **RC**, **Pin** or **Mark 1**.
2. **Wind and current**: wind measurement mode, TWD, TWS, current. Collapse it and a one-line summary stays visible.
3. Your results in large type, with the schematic oriented for you:
   - **RC**: bearing and length to the Pin, bearing and distance to Mark 1; Mark 1 at the top, RC on the right
   - **Pin**: bearing and length to RC, bearing and distance to Mark 1; same orientation as RC
   - **Mark 1**: course and distance from the line centre, bearings back to RC and Pin to check the position; the line at the top
4. **Fleet and line length** (collapsed): class, boats, level, manual line length.
5. **Move a point** (collapsed): rotate the Pin around RC, RC around the Pin, or Mark 1 around the line centre,
   keeping the distance from the pivot. Degrees -> metres gives the distance to move (chord `2·d·sin(X/2)`) and the
   heading to move on; metres -> degrees gives the resulting rotation.

### Upwind

How long to make the upwind leg: Mark 1 distance in large type (NM and metres), estimated time and target time as
bars, estimated upwind speed and a simple schematic. Enter the distance directly, or a target time from which the
distance is computed at the estimated speed. Class, TWS and fleet level come from the Line page.

### Details

Language, calculation details (full diagram, all values, bearings table, Rule 3 switch), advanced settings,
recompute and reset.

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

- All bearings are true (0-359); results show whole degrees with three digits (005°), metres as integers, NM with 2 decimals
- TWD is entered as wind direction **from**; decimals are allowed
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
- `Bearing from RC to Mark 1` in the role view is the geometric bearing; `Bearing from RC corrected` in the details is the bearing to follow from RC to lay Mark 1: center-line bearing minus the Rule 3 parallax correction
- `Mark 1 Time Multiplier` affects only estimated time to Mark 1 (it does not move Mark 1)
- Inputs and advanced settings are saved in the browser (`localStorage`) and restored on reopening; `Reset Defaults` clears them but keeps the language and the open/closed sections

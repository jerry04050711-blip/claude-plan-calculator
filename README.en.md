# Claude Plan Value Calculator
[繁體中文](README.md) | English

A zero-backend, single-file offline HTML calculator (`index.html`) for comparing Claude `5X` / `20X` subscription costs, break-even days, 5-hour burst capacity, weekly quota floors, and source risk. Note: all UI labels and verdict text in `index.html` are in Traditional Chinese (not localized to English).

## Requirements & Quick Start (Offline)

Requires any modern browser supporting ES2020 `BigInt` and SVG (Chrome, Safari, Edge, Firefox). Open `index.html` directly offline—no build step or network needed. For an optional local HTTP preview, copy only `index.html` into a clean directory. Replace `PORT` with an available numeric port. Run the following command (stop with `Ctrl+C`):

```sh
python3 -m http.server --bind 127.0.0.1 PORT
# Open http://127.0.0.1:PORT/
```

## Synthetic Example & Expected Output

1. Enter baseline parameters: Official `5X` monthly `3000` NT$, billing days `30`, burst demand `1`, min weekly quota `80`%.
2. Add one fictional `5X` TWD sample: name `方案 A` (Plan A), unit price `2100`, qty `1`, estimated survival `25` days, 5h remaining `100`%, weekly remaining `90`%, source `官方本人自購` (Official self-purchased).
3. Expected output: The formula baseline is `NT$100`/day; the results table shows converted cost `NT$2,100`, effective daily cost `NT$84`, break-even day `21`, and verdict `合適` (Suitable). The SVG bar chart (located **below the input table and above the results table**) displays `84.0%` (`< 100%` break-even line).

## Assumptions, Privacy & Limitations

- **Model & precision**: Multipliers (`5X=1`, `20X=4`) are relative comparison baselines, not guaranteed platform token counts; survival days, FX rates, and remaining quotas are user estimates. Break-even days use exact `BigInt` ceiling; currency rounds to whole NT$; capacities compare exact decimal strings.
- **Browser privacy**: `index.html` is sandboxed with strict SHA-256 CSP, makes zero network calls, and stores nothing itself, but browser autofill, tab restore, caches, or extensions may still retain inputs. Use a private window on shared devices and close the tab when done.
- **No accounts or secrets**: Use anonymous labels (e.g., `方案 A`) only—never enter real accounts, emails, passwords, API keys, order IDs, or personal seller details.

## License

[MIT License](LICENSE).

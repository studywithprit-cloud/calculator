# Calculator with Memory

Evaluate arithmetic expressions, correct input and reuse a value with the memory controls.

**HTML · CSS · JavaScript**

## How it works

The expression reader separates individual values, products and sums. This lets multiplication take precedence over addition. The memory controls keep a running value while the display changes.

## Run locally

Run this command from the project folder, then open [calculator.html](http://127.0.0.1:8080/calculator.html).

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

## What to check

Calculate `2 + 3 × 4` and check for `14`. Add that result to memory, clear the display and recall it. Try backspace on a partially entered number.

## Scope and limitations

The browser handles arithmetic with JavaScript numbers. Decimal operations can show rounding effects.

## Usage notes

Type 0.1 + 0.2 and press Enter for 0.3. Results use 14 significant digits. M+ and M- evaluate expressions before updating memory. MC preserves the current expression. Press Escape to clear.

## Try the new behavior

Open Recent calculations to see the last ten successful calculations. Clear history removes the list without changing memory. Reloading also discards the list.

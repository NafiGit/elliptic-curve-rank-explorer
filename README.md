# Elliptic Curve Explorer

A single-page toy for looking at curves `y^2 = x^3 + a*x + b`, the objects the Birch and
Swinnerton-Dyer (BSD) rank conjecture is about.

- Canvas plot of the real curve, redrawn as you move the `a` and `b` sliders (integers from -30 to 30).
- Preset example curves, including one singular curve for comparison.
- Integer points found by checking every integer `x` from -30 to 30 for whether `x^3 + a*x + b` is a perfect square.
- Discriminant `-16*(4a^3 + 27b^2)`, with a warning when it is zero (singular, so not an elliptic curve).
- A short plain-English note on what rank means.

Everything is in `index.html`. It loads no external libraries or assets.

## Screenshots

![Elliptic Curve Explorer showing y^2 = x^3 - x with integer points (-1, 0), (0, 0) and (1, 0)](screenshots/explorer-default.png)

*Default view: y^2 = x^3 - x. Toy demo only, it does not compute rank.*

![Elliptic Curve Explorer after moving the sliders to y^2 = x^3 + 17, listing 10 integer points](screenshots/explorer-mordell-17.png)

*After moving the sliders to a = 0, b = 17: 10 integer points found in range. Toy demo only.*

## Run

From this directory:

```sh
python3 -m http.server
```

Then open <http://localhost:8000/>.

## What it does not do

- It does not compute rank, and it does not compute or approximate L-functions.
- It does not test or give evidence for the BSD conjecture.
- It does not find rational (non-integer) points, or integer points with `x` outside -30 to 30.
- It does not compute the group law, torsion subgroup or conductor.
- The number of integer points shown is not the rank.

## Disclaimer

This is a demo toy for building intuition. It is not a research tool, and its output should not be
relied on for mathematical work. Check claims about a specific curve against a source such as
[LMFDB](https://www.lmfdb.org/) or a computer algebra system.

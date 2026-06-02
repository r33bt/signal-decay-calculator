# Signal Decay Calculator

A tiny, dependency-free calculator that fits an **exponential decay** to a trading
signal's [Information Coefficient (IC)](https://microalphas.com/information-coefficient/)
across forward-return horizons, and returns:

- the signal's **half-life** (in trading days),
- the fitted **decay constant λ** and intercept **IC₀**, and
- a suggested **rebalancing cadence** that captures >75% of peak IC.

It's a single `index.html` — vanilla JS, inline SVG, no build step, no dependencies.
Open it in a browser, or host it anywhere static (GitHub Pages, S3, Netlify…).

## The model

Signal predictive power typically decays roughly exponentially with the forecast
horizon `h`:

```
IC(h) = IC₀ · e^(−λ·h)
```

The calculator takes the natural log of your observed IC values, fits a
**log-linear ordinary-least-squares regression** (`ln IC = a + b·h`), and recovers
`IC₀ = eᵃ` and `λ = −b`. The half-life follows as `t½ = ln(2) / λ`. Only positive
IC observations are used (you can't take the log of a non-positive number, and a
negative IC at a horizon usually means the signal has inverted, not decayed).

This is a deliberately simple, transparent fit — useful for getting a first read on
how fast an alpha fades and how often it's worth rebalancing to harvest it. It is
**not** investment advice. See the methodology write-up:
[Signal Decay Patterns](https://microalphas.com/signal-decay-patterns/).

## Usage

Open `index.html` in any modern browser. Enter your signal's IC at each horizon
(defaults are illustrative), click **Calculate decay**, and read off the half-life,
decay constant, and rebalancing guidance, plus a plotted decay curve.

## Embedding

A hosted, always-current version lives at
**https://microalphas.com/tools/signal-decay-calculator/** and can be embedded:

```html
<iframe src="https://microalphas.com/tools/signal-decay-calculator/" width="720" height="600" frameborder="0" loading="lazy" title="Signal Decay Calculator"></iframe>
<p style="font:13px/1.4 sans-serif;margin:6px 0 0">Powered by the <a href="https://microalphas.com/tools/signal-decay-calculator/">Signal Decay Calculator</a> from <a href="https://microalphas.com/">Micro Alphas</a></p>
```

## Credit

Built by **[Micro Alphas](https://microalphas.com)** — a free, ad-free reference on
quantitative signal research (how teams find, evaluate, and protect alpha-generating
signals). Related reading:

- [Information Coefficient (IC): how to measure signal skill](https://microalphas.com/information-coefficient/)
- [Information Ratio (IR)](https://microalphas.com/information-ratio/)
- [Factor Decay](https://microalphas.com/factor-decay/)
- [Reading list — the foundational papers](https://microalphas.com/reading-list/)

## License

MIT — see [LICENSE](LICENSE). Free to use, fork, and embed.

# Preisach hysteresis simulator

An interactive, browser-based Preisach model for polarization (or magnetization) switching hysteresis. Describe the hysteron population as a sum of Gaussians, choose a field history, and the page plots the resulting hysteresis loop next to the hysteron distribution it comes from.

**Live page:** https://xiaoshanxu.github.io/Preisach-hysteresis/

It is a single self-contained HTML file with no dependencies and no build step, and it works on phones.

## The model

The sample is a collection of hysterons. Each one switches up when the field rises above its up-switching field `Hu` and switches down when the field falls below its down-switching field `Hd`, with `Hu > Hd`. Each hysteron is described by

- `Hc = (Hu − Hd) / 2`, its coercive field (half the loop width)
- `Hb = (Hu + Hd) / 2`, its bias (loop center)

The distribution of hysterons is a sum of 2D Gaussians in `(Hc, Hb)`. In the `(Hu, Hd)` plane, each Gaussian with center `(Hc0, Hb0)`, spreads `σC` and `σB`, and amplitude `A` is

```
ρ(Hu, Hd) = A / (4π σC σB) · exp{ −[ (Hu − Hd − 2·Hc0)² / (8σC²) + (Hu + Hd − 2·Hb0)² / (8σB²) ] }
```

restricted to the physical region `Hu > Hd`.

**Switching rule.** When a field `H` is applied, every hysteron with `Hu < H` becomes up and every hysteron with `Hd > H` becomes down, regardless of history. All the others keep their previous state, and this is where the memory of the history comes from. The polarization is the sum of `state × ρ` over the grid, multiplied by `dH²` so that it approximates the integral.

The initial state is all zeros, representing a demagnetized sample. A field history that starts at 0 therefore begins with the virgin curve. Any other starting field is applied before the sweep.

## Using the page

- **Gaussians.** Enter `Hc`, `Hb`, `σC`, `σB` and the amplitude for each population. Add or remove rows as needed.
- **Field history.** Enter turning points in order, for example `0, 4, -4, 4`. The field is stepped between them on the grid. Two presets give a virgin curve plus major loop, and a set of shrinking minor loops.
- **Grid step.** The default is 0.02. The range is chosen automatically from the Gaussians and the history, and the grid is capped at about 700 points per side.
- **Normalize.** Divides the polarization by the total amplitude so that saturation is ±1.
- **Distribution map.** Switch between `Hu` vs. `Hd` and `Hc` vs. `Hb` axes. The `Hc`–`Hb` view evaluates the Gaussians directly, so it shows the distribution as specified.
- **Show switched state.** Colors each hysteron in the map by its final state: up, down, or untouched. A black corner in the `Hu`–`Hd` view marks the last applied field.

## Running locally

Download `index.html` and open it in any modern browser.

## Author

Xiaoshan Xu, FerroThinFilms Lab, University of Nebraska–Lincoln.

## License

MIT. See `LICENSE`.

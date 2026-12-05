# Speedsolving

!!! warning "This page is only useful after completing your first solve. See [How do I learn to solve the 3×3×3×3?](/faq.md#how-do-i-learn-to-solve-the-3333)."

If you want to get faster, there are a few broad strategies:

- **Do fewer moves**
    - Practice recognizing more efficient solutions (slow solving)
    - Use a more efficient method
    - Use a freer solving order with coarse-grained piece filters
- **Improve recognition**
    - Practice recognition
    - Use an easier method
    - Use a fixed solving order with fine-grained piece filters
- **Improve execution**
    - Practice solving
    - Use 1 key per twist (default 3^4^ keybinds require 2)
    - Place keybinds in easier-to-reach places

Currently this page primarily covers 3^4^, but in the future it may include other puzzles.

[solves by top speedsolvers]: https://lb.hypercubing.xyz/puzzle?id=2

## Method

[3-Block]: /methods/3x3x3x3/3block.md
[CFOP]: /methods/3x3x3x3/cfop.md

As of 2026, [3-Block] and [CFOP] are both considered competitive, although 3-Block has an advantage by being more move-efficient. 3-Block solvers generally place the cross on O to keep unsolved pieces in the center of the projection where they are more visible, while CFOP solvers generally place the cross on D to mimic the typical 3D perspective.

For F2L, see [Generalized F2L Terminology](https://www.youtube.com/watch?v=-6eJbnhuGaQ) and watch [solves by top speedsolvers] to see how they solve cases.

For the last cell, see [OLL-4](/methods/3x3x3x3/cfop.md#oll-4), [PLL-4](/methods/3x3x3x3/cfop.md#pll-4), and [RKT Cancel Algorithms](/algorithms/rkt-cancel-algs.md).

## Filters

There is a tradeoff between fine-grained filters, which reveal few additional pieces at a time (making recognition easier), and coarse-grained filters, which reveal many additional pieces at a time (enabling further lookahead and freer solving order).

See the [3-Block] and [CFOP] pages for premade filters you can use as a starting point. In HSC1: Tools → Piece Filters → Presets → Edit presets → :material-pencil: Edit as plaintext. We recommended that you learn [how to make your own piece filters](/faq.md#how-do-i-use-piece-filters-in-hyperspeedcube) as well.

## Keybinds

The default 3^4^ keybinds in Hyperspeedcube use 2 keys per move: one "grip" key that must be held, and one "twist" key that must be pressed. Keybinds that use 1 key per move are more than 2x faster than default keybinds because you do not need to time the release of keys.

The challenge with 1-key-per-move keybinds is that only ~40 keys that are easily reachable on a typical computer keyboard. This can be mitigated in a few ways:

- Adding rotations to access other moves
- Using separate keybind sets for stages of the solve
- Keeping 2-key-per-move keybinds alongside 1-key-per-move keybinds

For 3-Block, we recommend prioritizing moves on the R and I cells while still having some way to access other twists. For example, a simple improvement to the default keybinds is adding keys for `RO` and `RI`, which reduces the number of keypresses required for RKT by 50% because the I grip can be held while executing a full algorithm. Note that this offers _more_ than a 50% speed improvement because there is no need to time releases.

See [solves by top speedsolvers] for ideas when designing keybinds. Keybinds tend to vary by person much more than filters, so we recommend that you learn [how to make your own keybinds](/faq.md#how-do-i-use-keybinds-in-hyperspeedcube).

# Progression

There are many paths to learn hypercubing. That said, certain puzzles have been identified by the community as good introductions or prerequisites to other puzzles, or are well-known for being _good puzzles_ in one way or another.

If you are wondering "What puzzle should I solve next?" then this page is for you. Start with the puzzles in the flowchart; if you've solved all of the ones there, then see the lists.

## Key

```mermaid
flowchart TB
    classDef default stroke: #9E9E9E, fill: #ff770000, stroke-width: 2px
    classDef dim2 stroke: #B8860B, stroke-width: 6px
    classDef dim3 stroke: #278a40, stroke-width: 6px
    classDef dim4 stroke: #ab47bd, stroke-width: 6px
    classDef dim5 stroke: #00427f, stroke-width: 6px
    classDef phys stroke: #a4432f, stroke-width: 6px

    2d(2D):::dim2
    3d(3D):::dim3
    4d(4D):::dim4
    5d(5D):::dim5
    phys(Physical 4D):::phys
```

Difficulties are relative. Do not be discouraged if puzzles labeled "easy" here are difficult at first. These puzzles have been selected because they each teach something new, and learning new ways of thinking is _always_ challenging.

## Cubes and hypercubes

If you don't know how to solve a 3×3×3 or 3×3×3×3, see the [FAQ](/faq.md#how-do-i-learn-to-solve-the-3333) first.

```mermaid
flowchart TB
    classDef default stroke: #9E9E9E, fill: #ff770000, stroke-width: 2px
    classDef dim2 stroke: #B8860B, stroke-width: 6px
    classDef dim3 stroke: #278a40, stroke-width: 6px
    classDef dim4 stroke: #ab47bd, stroke-width: 6px
    classDef dim5 stroke: #00427f, stroke-width: 6px
    classDef phys stroke: #a4432f, stroke-width: 6px

    start((Start))
    --> 33(3×3×3):::dim3
    --> 43(4×4×4+):::dim3
    33 --> 23(2×2×2):::dim3

    33 --> 34(3×3×3×3):::dim4
    34 & 43 ---> 44(4×4×4×4+):::dim4
    34 --> 24(2×2×2×2):::dim4
    24 --> phys24(Physical 2×2×2×2):::phys
    phys24 & 34 --> phys34(Physical 3×3×3×3):::phys
    34 --> 5D(5D+):::dim5
```

## Other shapes

```mermaid
flowchart TB
    classDef default stroke: #9E9E9E, fill: #ff770000, stroke-width: 2px
    classDef dim2 stroke: #B8860B, stroke-width: 6px
    classDef dim3 stroke: #278a40, stroke-width: 6px
    classDef dim4 stroke: #ab47bd, stroke-width: 6px
    classDef dim5 stroke: #00427f, stroke-width: 6px
    classDef phys stroke: #a4432f, stroke-width: 6px

    subgraph nj3["Other 3D"]
        pyraminx(Pyraminx):::dim3
        megaminx(Megaminx):::dim3
        fto(FTO):::dim3
        ft_prisms("<b>FT Prisms</b><br/>{5}×{}<br/>{6}×{}"):::dim3
    end
    33(3×3×3):::dim3 --> nj3

    subgraph plat4d["Other 4D"]
        pyraminx --> 4simplex(4-Simplex A/B/C/D):::dim4
        fto --> fto4d("16-Cell<br/>24-Cell"):::dim4
        ft_prisms --> duoprisms("<b>FT Duoprisms</b><br/>{5}×{5}<br/>{6}×{5}<br/>{6}×{6}"):::dim4
    end
    33 --> 34(3×3×3×3):::dim4 --> plat4d

    %% rank constraint only: no visible edge
    nj3 ~~~ plat4d
```

### Community favorites

#### Easy

- Reflecube (mirror & twist)
- 3×3×3×1
- Pyraminx Crystal
- Mixup Cube
- Skewb
- {4}×{4}
- 120-Cell

#### Intermediate

- Other FT Dodecahedra: Starminx, Megaminx Crystal, Pentultimate

#### Hard

- Complex 3×3×3
- Laminated Megaminx

## Tilings

Most of these puzzles are available in [MagicTile](https://roice3.org/magictile/).

```mermaid
flowchart TB
    classDef default stroke: #9E9E9E, fill: #ff770000, stroke-width: 2px
    classDef dim2 stroke: #B8860B, stroke-width: 6px
    classDef dim3 stroke: #278a40, stroke-width: 6px
    classDef dim4 stroke: #ab47bd, stroke-width: 6px
    classDef dim5 stroke: #00427f, stroke-width: 6px
    classDef phys stroke: #a4432f, stroke-width: 6px

    33mt("3×3×3<br/>(tiling view)"):::dim2
    33mt --> kq(Canon-Cut Klein Quartic):::dim2
    33mt --> torus(Torus Rubik):::dim2
    33mt --> klein(Klein Bottle Rubik):::dim2
    klein --> hemimegaminx(Hemimegaminx):::dim2
```

### Community favorites

#### Easy

- [Loopover](https://loopover.xyz/)

#### Intermediate

- FT Square Tiling (Euclidean → Torus → {4,4} 9-Color → Face Twisting → F0.33:0:1)
- Systolic Classic (Hyperbolic → Klein Quartic → {7,3} -> Systolic Classic)

#### Hard

- [Complex Loopover](https://milojacquet.com/loopover/complex)

## Jumbling puzzles

These puzzles are all available in [pCubes](https://twistypuzzles.com/forum/viewtopic.php?t=27054).

Start with Astroid Attack \[sic].

### Community favorites

#### Easy

- Fenzy series

#### Intermediate

- Curvy Copter / Helicopter Cube

#### Hard

- Bagua Cube
- Twins Skewb

## Circle puzzles

Most of these puzzles are available in [circleguy](https://hypercubing.xyz/circleguy/).

### Easy

- [Sphenic Biaxe](https://hypercubing.xyz/sphenic-biaxe/), various combinations
- Triangle (3 Circles)
- Sphenic Triaxe Oriented (3 Circles)
- Ring (6 Circles)
- Pleione 77 (2 Circles → Pleione-Like)

### Intermediate

- Stars (2 Circles → Pentagons)

### Hard

- Sirius (2 Circles → Hexagons)
- Geranium (5 Circles)

## Extreme

- Arecibo (2 Circles → Triangles)
- Squares (2 Circles → Squares)

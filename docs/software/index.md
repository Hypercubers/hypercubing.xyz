# Software

Since building [physical representations](/puzzles/physical/index.md) of higher-dimensional puzzles is challenging, we use computer software to simulate them.

If you are using macOS or Linux, you can download all of the major hypercubing programs at once via the [Hypercubing Definitive Edition](https://github.com/JosieElliston/hypercubing-definitive-edition/).

## What program should I download?

We recommend [Hyperspeedcube][hsc] to get started.

If you want macro support (recorded sequences of moves) or other 4D puzzles, [Magic Cube 4D][mc4d] is a good option.

- For 5D+ puzzles: [Magic Cube 5D][mc5d], [Magic Cube 7D with Keybinds][mc7d-kb], and [Magic Puzzle Ultimate][mpu]
- For puzzles in non-Euclidean geometries: [MagicTile][mt]
- For 3D puzzles: [Hydropyrum][hydropyrum] (small/curated selection, runs in browser) or [pCubes][pcubes] (larger selection, Windows-only)

For hypercubing on mobile devices, see [Android apps](#android-apps) or [iOS apps](#ios-apps).

## General cubing & hypercubing

<!-- %features{mksftMTcpv} -->
<!-- %platforms{wlab} -->

??? question "What do the icons mean?"
    - :material-mouse: Mouse controls
    - :material-keyboard: Keyboard controls
    - :material-keyboard-settings: Customizable keyboard controls
    - :material-magnify: Find/filter piece by color
    - :material-eye: Find/filter pieces by type
    - :material-timer: Timer
    - :material-script-text-play: Macros
    - :material-form-textbox: Move input
    - :material-palette-swatch: Custom colors
    - :material-pencil-plus: Custom puzzles
    - :material-virtual-reality: VR support

| Program                                     |                                                           Platforms | Features              | Puzzles                 |
| ------------------------------------------- | ------------------------------------------------------------------: | --------------------- | ----------------------- |
| [Hyperspeedcube][hsc]                       |              [:material-language-rust:][hsc-src] • %platforms{wlab} | %features{mKsft__c__} | {1-9}^{3-4}^            |
| [Magic Cube 4D][mc4d]                       |             [:material-language-java:][mc4d-src] • %platforms{wla_} | %features{m____M_cp_} | 4D via Schläfli symbol  |
| [MagicTile][mt]                             |             [:material-language-csharp:][mt-src] • %platforms{wla_} | %features{m____M_cp_} | 2D tilings              |
| [Magic Puzzle Ultimate][mpu]                |            [:material-language-csharp:][mpu-src] • %platforms{w___} | %features{m__ftM_cp_} | 3D+ doctrinaire         |
| [Magic Cube 7D][mc7d]                       |           [:material-language-csharp:][mc7d-src] • %platforms{w___} | %features{m_sftM_c__} | {3-5}^{4-7}^            |
| [MC7D-KB][mc7d-kb][^mc7d-mac]               |        [:material-language-csharp:][mc7d-kb-src] • %platforms{w_a_} | %features{mKsftM_c__} | {2-7}^{4-7}^            |
| [Magic Cube 5D][mc5d]                       |              [:material-language-cpp:][mc5d-src] • %platforms{w___} | %features{m_sf_M_c__} | {2-7}^5^                |
| [Magic Cube 4D VR][mc4d-vr]                 |                                 :material-unity: • %platforms{wl__} | %features{_________v} | 3^4^                    |
| [Flat Hypercube][flat]                      |             [:material-language-rust:][flat-src] • %platforms{wla_} | %features{_Ksf___c__} | {1-32k}^{1-32k}^        |
| [Gelatinbrain][gelatinbrain][^gelatinbrain] |                         :material-language-java: • %platforms{wla_} | %features{m_____T___} | many cursed things      |
| [pCubes][pCubes]                            |                                                    %platforms{w___} | %features{m___t___p_} | nearly every 3D puzzle  |
| [Ultimate Magic Cube][umc]                  |                                                    %platforms{w___} | %features{m___t___p_} | platonic 3D             |
| [Ultimate Magic Cube 2][umc]                |                       :material-language-csharp: • %platforms{w___} | %features{m___t_____} | platonic + misc 3D      |
| [Hydropyrum][hydropyrum][^hydropyrum]       | [:material-language-javascript:][hydropyrum-src] • %platforms{___b} | %features{m_______p_} | symmetric 3D + jumbling |
| [Twizzle Explorer][twizzle]                 |    [:material-language-javascript:][twizzle-src] • %platforms{___b} | %features{mk____T_p_} | many 3D puzzles         |
| [IsoCubeSim][ics]                           |                         :material-language-java: • %platforms{wla_} | %features{m___t___p_} | AxBxC, N-layer megaminx |
| [Twisty Puzzles 2D][tp2d][^tp2d]            |       [:material-language-typescript:][tp2d-src] • %platforms{___b} | %features{m___t_____} | rotating-circle puzzles |
| [Geraniums Pot][gpot][^wine]                |           [:material-language-python:][gpot-src] • %platforms{wla_} | %features{m_______p_} | rotating-circle puzzles |
| [circleguy]                                 |        [:material-language-rust:][circleguy-src] • %platforms{wl_b} | %features{mK______p_} | rotating-circle puzzles |

[hsc]: /software/hyperspeedcube.md
[hsc-src]: https://github.com/HactarCE/Hyperspeedcube
[mc4d]: /software/magiccube4d.md
[mc4d-src]: https://github.com/cutelyaware/magiccube4d
[mt]: http://roice3.org/magictile/
[mt-src]: https://github.com/roice3/MagicTile
[mpu]: /software/magicpuzzleultimate.md
[mpu-src]: https://github.com/cutelyaware/MPUlt
[mc5d]: http://www.gravitation3d.com/magiccube5d/
[mc5d-src]: https://github.com/roice3/MagicCube5D
[mc7d]: https://superliminal.com/andrey/mc7d/
[mc7d-src]: https://superliminal.com/andrey/mc7d/MC7D-src-orig.zip
[mc7d-kb]: https://github.com/Aegyo/mc7d-kb
[mc7d-kb-src]: https://github.com/Aegyo/mc7d-kb
[mc4d-vr]: https://store.steampowered.com/app/2413000/Magic_Cube_4D_VR/
[flat]: https://github.com/milojacquet/flat-hypercube
[flat-src]: https://github.com/milojacquet/flat-hypercube
[gelatinbrain]: https://github.com/Hypercubers/gelatinbrain/
[pCubes]: https://twistypuzzles.com/forum/viewtopic.php?t=27054
[umc]: https://web.archive.org/web/20250125144410/http://ultimatemagiccube.com/
[hydropyrum]: https://hydropyrum.github.io/puzzle/
[hydropyrum-src]: https://github.com/hydropyrum/puzzle
[twizzle]: https://alpha.twizzle.net/explore/
[twizzle-src]: https://github.com/cubing/cubing.js
[ics]: https://mzrg.com/rubik/iso/
[tp2d]: https://twistypuzzles2d.vercel.app/
[tp2d-src]: https://github.com/gloomyswan/twisty-puzzles-2d
[gpot]: https://github.com/grigorusha/GeraniumsPot/
[gpot-src]: https://github.com/grigorusha/GeraniumsPot/
[circleguy]: https://github.com/henrydukepickle/circleguy
[circleguy-src]: https://github.com/henrydukepickle/circleguy

[^gelatinbrain]: Full name: gelatinbrain's Virtual Magic Polyhedra (permutationpuzzles)
[^hydropyrum]: Official name is unclear; its author, hydropyrum, describes it as "a simulator of twisty puzzles that uses exact arithmetic to compute all moves without roundoff error"
[^mc7d-mac]: Runs on macOS via Wine; download here: [MC7D-KB wine wrapper made by thatcomputerguy](https://cloud.hypercubing.xyz/s/YfGpM3rMoAEMrtC)
[^tp2d]: Web port of Geraniums Pot
[^wine]: Runs on macOS via Wine

## Specific puzzles

| Program                                    |                                                 Platforms | Features              | Puzzle                   |
| ------------------------------------------ | --------------------------------------------------------: | --------------------- | ------------------------ |
| [Magic Hyperbolic Tile][mht633]            |                                          %platforms{w___} | %features{m_sftM_c__} | {6,3,3} (7 quotients)    |
| [Magic Simplex 5D][ms5d]                   | [:material-language-csharp:][ms5d-src] • %platforms{w___} | %features{m_sftM_c__} | 5D simplex (+ recuts)    |
| [Magic120Cell][m120c]                      |   [:material-language-cpp:][m120c-src] • %platforms{w___} | %features{m_sf_M_c__} | 120-cell (+ recolorings) |
| [Nan Ma's 11-cell][11cell]                 |               :material-language-java: • %platforms{wla_} | %features{m__f_MTc__} | 11-cell                  |
| [Eleven Cell 3D][elevencell3d]             |     [:simple-scala:][elevencell3d-src] • %platforms{wla_} | %features{m_________} | 11-cell                  |
| [Twisty Prisms][twisty-prisms]             |                       :simple-scratch: • %platforms{___b} | %features{mk________} | certain 3D prisms        |
| [qCubes and qMinx]                         |         :material-language-javascript: • %platforms{___b} | %features{_k____T___} | cubes, (hemi)dodecahedra |
| [Zasharan2's physical 2^4^][zasharan phys] |         :material-language-javascript: • %platforms{___b} | %features{_K___M_c__} | Physical 2x2x2x2         |

[ms5d]: https://superliminal.com/andrey/ms5d/
[ms5d-src]: https://superliminal.com/andrey/ms5d/Simplex5dSrc.zip
[m120c]: http://www.gravitation3d.com/magic120cell/
[m120c-src]: https://github.com/roice3/Magic120Cell
[11cell]: https://superliminal.com/cube/ElevenCell.jar
[elevencell3d]: https://github.com/SuperSnowman16/ElevenCell3D/releases/latest
[elevencell3d-src]: https://github.com/SuperSnowman16/ElevenCell3D/
[mht633]: https://superliminal.com/andrey/mht633/
[twisty-prisms]: https://staff.fim.uni-passau.de/kreuzer/TP/TwistyPrisms.html
[qCubes and qMinx]: https://mzrg.com/js/
[zasharan phys]: https://zasharan2.github.io/2x2x2x2/

### 1D and 2D puzzles

- [k-Card Game](https://masonhorne.github.io/k-Card-Game/)
- [Loopover](https://loopover.xyz/)
- [Heav's Relocation Puzzle](https://github.com/heav-4/relocation)
- [Slidysim](https://play.slidysim.com/)
- [Luna's "Green" (generalization of Lights Out and Green The Board)](https://github.com/Sonicpineapple/Green)
- [Sphenic Biaxe](https://hypercubing.xyz/sphenic-biaxe/)

### Complex & laminated puzzles

- [Complex Loopover](https://milojacquet.com/loopover/complex)
- [Complex Cube](https://twistypuzzles.com/forum/viewtopic.php?f=1&t=22353)
- [Luna's Complex Puzzles](https://sonicpineapple.github.io/Complex-Puzzles/Complex.html)
- [Milo's laminated puzzles](https://github.com/milojacquet/laminated)
- [Ema's Complex Hemicube Puzzle](https://github.com/OneTrickPoro/Complex-Hemicube-Puzzle)

### Other

- [Nan Ma's puzzles](https://www.nan.ma/) (Reflecube, Lollipop, Clockwork Cube, and more)
- [Akkei's physical 3^4^ program][akkei-phys]
- [Rayzchen's 3to4++](https://github.com/rayzchen/3to4pp) (Physical 3^4^) ([web version](https://3to4pp.pages.dev/))
- [Rayzchen's 3to4++ (fork with quicker animations)](https://github.com/gwstaten/3to4pp)
- [Arnaud Chéritat's Hungarian Rings](https://www.math.univ-toulouse.fr/~cheritat/AppletsDivers/AnneauxHongrois/)
- [Magic Cube 3D](https://github.com/rzhao271/MC3D/releases/latest/)
- [MagmaMcFry's Quaternion Cube](https://magmamcfry.github.io/QuaternionCube/)
- [TwistyPuzzles by CasualCuber](https://casualcuber.bitbucket.io/)
- [Banderson's "sus non-associative puzzle"](https://github.com/lopidoff/sus-non-ass-puzzle-family)
- [Quantum Loopover by Nan Ma and Melinda Green](https://www.nan.ma/QuantumLoopover/)
- [INVOLUTE — Interactive Sporadic Group Puzzles and Point Clouds by QuirkyCubes (Chandler)](https://involute.chandler.io/)

[akkei-phys]: https://drive.google.com/drive/folders/1xBEKkGYIFKSAcIgJjPCIx_W0vdJawuZ0

## Android apps

Hypercubing on mobile devices is not recommended; however, if this is your only option, these apps are available for Android:

- [Magic Cube 4D (Raynefork)](https://play.google.com/store/apps/details?id=me.rayzz.magiccube4d) (recommended)
- <strike>[Magic Cube 4D](https://play.google.com/store/apps/details?id=com.superliminal.magiccube4d)</strike> (superseded by Raynefork)
- [Twisted 4D](https://play.google.com/store/apps/details?id=dev.twisted4d.app) ([source](https://github.com/david3x3x3/twisted4d/))

## iOS apps

There are no known apps for hypercubing on iOS.

If you're able to connect an external mouse & keyboard, the [web version of Hyperspeedcube][hsc-web] may work on mobile devices but it's not officially supported.

[hsc-web]: https://hypercubing.xyz/hyperspeedcube/

## Tools

### Geometry

- [Orb](https://milojacquet.com/twisty/orb), for planning puzzle cut depths
- [Twisty Vision](https://www.brandonenright.net/twistyvision.html), also for planning cut depths, with both planar and conical cuts
- [Dynamic Orbit Tracing Simulator (DOTS)](https://b10101101.github.io/DOTS-advanced/DOTS___v1.8.7_standalone.html), for designing circle puzzles
- [Discrete Hopf Fibration](https://www.inf.fu-berlin.de/inst/ag-ti/software/DiscreteHopfFibration/), for exploring swirlchora to build puzzles from
- [Puzzle Explorer](https://puzzle-explorer.chandler.io/) by QuirkyCubes (Chandler)

### Search

See [Computer-Assisted Solving](/history/computer-assisted.md) for more info about computer-assisted solvers, including Cube Explorer, MagicCubeNdSolve, Hypersolve, robodoan.

- [RocKeT](https://github.com/HactarCE/rocket), for finding RKT cancels for 3D algorithms

### Other

- [hscfilter](https://milojacquet.com/hscfilter), for generating HSC1 filter strings
- [hsc1_filter_tools](https://github.com/JosieElliston/hsc1_filter_tools), for generating HSC1 filter strings
- [Hyperscrambler](https://github.com/JosieElliston/hyperscrambler), for generating custom HSC1 scrambles
- [mousekeybinds](https://github.com/TheCubeDude/mousekeybinds), for adding keyboard controls to mouse-controlled programs
- [Grippy](https://github.com/HactarCE/grippy), for analyzing algorithms using [grip theory](/theory/grip-theory/index.md)

## Games

This is not a complete list of 4D games. This is specifically 4D software that hypercubers often recommend for understanding 4D geometry better.

- [4D Blocks](https://www.urticator.net/blocks/)
- [Tesserxel](https://wxyhly.github.io/tesserxel/examples/) (4D physics)

## Visualizations

- [IMAC2 Rubik4D by Oradimi, melokye, and MMeche](https://github.com/melokye/IMAC2_Rubik4D)

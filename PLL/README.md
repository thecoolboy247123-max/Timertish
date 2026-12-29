# PLL (Permute Last Layer) — all 21 cases

One image per case, named `PLL_<name>.png`. Each image shows the case that the sequence next to it solves, exactly as drawn.

## How to read the images

- Yellow is on top. The **front face is at the bottom of the image**, so the alg is performed from exactly this view.
- The top is fully oriented (all yellow). Colored bars around the edge are the side stickers of the top layer.
- Colors: green front, orange right, blue back, red left.
- Some algs need a U turn before or after them to line up. Those turns are in the **AUF** columns, so `AUF before` + algorithm + `AUF after` solves the picture exactly.

## Notation

`R L U D F B` are face turns, `'` is counter-clockwise and `2` is a half turn. Lowercase `r l u d f b` are wide turns (two layers), `M` is the middle slice (turns like `L`), and `x y z` are whole-cube rotations.

## Cases

| Preview | File | Case | Algorithm | AUF before | AUF after |
|:--:|---|:--:|---|:--:|:--:|
| <img src="PLL_Aa.png" width="90"> | `PLL_Aa.png` | Aa Perm | `x R' U R' D2 R U' R' D2 R2 x'` | — | — |
| <img src="PLL_Ab.png" width="90"> | `PLL_Ab.png` | Ab Perm | `x R2 D2 R U R' D2 R U' R x'` | — | — |
| <img src="PLL_E.png" width="90"> | `PLL_E.png` | E Perm | `x' R U' R' D R U R' D' R U R' D R U' R' D' x` | — | — |
| <img src="PLL_F.png" width="90"> | `PLL_F.png` | F Perm | `R' U' F' R U R' U' R' F R2 U' R' U' R U R' U R` | — | — |
| <img src="PLL_Ga.png" width="90"> | `PLL_Ga.png` | Ga Perm | `R2 U R' U R' U' R U' R2 D U' R' U R D'` | — | `U` |
| <img src="PLL_Gb.png" width="90"> | `PLL_Gb.png` | Gb Perm | `R' U' R U D' R2 U R' U R U' R U' R2 D` | — | `U` |
| <img src="PLL_Gc.png" width="90"> | `PLL_Gc.png` | Gc Perm | `R2 U' R U' R U R' U R2 D' U R U' R' D` | — | `U` |
| <img src="PLL_Gd.png" width="90"> | `PLL_Gd.png` | Gd Perm | `R U R' U' D R2 U' R U' R' U R' U R2 D'` | — | `U` |
| <img src="PLL_H.png" width="90"> | `PLL_H.png` | H Perm | `M2 U M2 U2 M2 U M2` | — | — |
| <img src="PLL_Ja.png" width="90"> | `PLL_Ja.png` | Ja Perm | `x R2 F R F' R U2 r' U r U2 x'` | — | — |
| <img src="PLL_Jb.png" width="90"> | `PLL_Jb.png` | Jb Perm | `R U R' F' R U R' U' R' F R2 U' R'` | — | `U'` |
| <img src="PLL_Na.png" width="90"> | `PLL_Na.png` | Na Perm | `R U R' U R U R' F' R U R' U' R' F R2 U' R' U2 R U' R'` | — | — |
| <img src="PLL_Nb.png" width="90"> | `PLL_Nb.png` | Nb Perm | `R' U R U' R' F' U' F R U R' F R' F' R U' R` | — | — |
| <img src="PLL_Ra.png" width="90"> | `PLL_Ra.png` | Ra Perm | `R U' R' U' R U R D R' U' R D' R' U2 R'` | — | `U'` |
| <img src="PLL_Rb.png" width="90"> | `PLL_Rb.png` | Rb Perm | `R' U2 R U2 R' F R U R' U' R' F' R2` | — | `U'` |
| <img src="PLL_T.png" width="90"> | `PLL_T.png` | T Perm | `R U R' U' R' F R2 U' R' U' R U R' F'` | — | — |
| <img src="PLL_Ua.png" width="90"> | `PLL_Ua.png` | Ua Perm | `M2 U M U2 M' U M2` | — | — |
| <img src="PLL_Ub.png" width="90"> | `PLL_Ub.png` | Ub Perm | `M2 U' M U2 M' U' M2` | — | — |
| <img src="PLL_V.png" width="90"> | `PLL_V.png` | V Perm | `R' U R' U' y R' F' R2 U' R' U R' F R F` | — | — |
| <img src="PLL_Y.png" width="90"> | `PLL_Y.png` | Y Perm | `F R U' R' U' R U R' F' R U R' U' R' F R F'` | — | — |
| <img src="PLL_Z.png" width="90"> | `PLL_Z.png` | Z Perm | `M' U M2 U M2 U M' U2 M2` | — | `U'` |

These are one commonly used algorithm per case; most cases have many good alternatives.

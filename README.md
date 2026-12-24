# Basic Training in Mathematics

A LaTeX transcription of R. Shankar, *Basic Training in Mathematics: A Fitness Program for Science Students* (Plenum Press, 1995), re-set on A4 (the printed page is 155 x 235 mm). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, dedication, table of contents; inputs the other files |
| `preface.tex` | Preface, Note to the Instructor, Note to the Student (book pp. vii-xii, scanned PDF pp. 6-10) |
| `chapter1.tex` | 1 Differential Calculus of One Variable (book pp. 1-31, scanned PDF pp. 14-44) |
| `chapter2.tex` | 2 Integral Calculus (book pp. 33-49, scanned PDF pp. 45-61) |
| `chapter3.tex` | 3 Calculus of Many Variables (book pp. 51-74, scanned PDF pp. 62-85) |
| `chapter4.tex` | 4 Infinite Series (book pp. 75-88, scanned PDF pp. 86-99) |
| `chapter5.tex` | 5 Complex Numbers (book pp. 89-105, scanned PDF pp. 100-116) |
| `chapter6.tex` | 6 Functions of a Complex Variable (book pp. 107-147, scanned PDF pp. 117-157) |
| `chapter7.tex` | 7 Vector Calculus (book pp. 149-204, scanned PDF pp. 158-213) |
| `chapter8.tex` | 8 Matrices and Determinants (book pp. 205-228, scanned PDF pp. 214-237) |
| `chapter9.tex` | 9 Linear Vector Spaces (book pp. 229-303, scanned PDF pp. 238-312) |
| `chapter10.tex` | 10 Differential Equations (book pp. 305-349, scanned PDF pp. 313-357) |
| `answers.tex` | Answers (book pp. 351-357, scanned PDF pp. 358-364) |
| `index.tex` | Index (book pp. 359-365, scanned PDF pp. 365-371) |
| `figures/figC-NN.tex` | The figures, redrawn in TikZ, one `tikzpicture` per file |
| `cover/` | A4 cover; the PDF is included as a full page |

The book is complete. The printed contents are replaced by a generated table; the copyright page is left out.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan. Pages 32, 50, 106, 148, 304, 350 and 358 are blank and are not in the scan.
- **Equations** keep the printed numbers: `\eqn{1.2.3}`; `\er{1.2.3}` prints "(1.2.3)" and links to it. `\fr`, `\sr`, `\chr`, `\probr` do the same for figures, sections, chapters and problems.
- **Problems and definitions:** `\begin{problem}{1.6.12}[Implicit Differentiation]`, `\begin{definition}{1.1}`; italic text, in which `\emph` gives upright words, as in the book.
- **Theorems, vectors, kets:** `\begin{theorem}{9.3}` with `\proofhead` and `\proofend`; `\vect{A}`; `\del` is the bold nabla of gradient, divergence and curl, while the Laplacian `\nabla^2` is light, as in the book; `\ket`, `\bra`, `\braket`, `\me`.
- **Answers and index:** `\answer{1.6.1}` links the number to the problem. The index keeps the page numbers of the printed book; `\pg{118}` links to the place where that page begins.
- **Fine print:** the passages the author marks as optional are in the `fineprint` environment (small sans-serif).
- **Footnotes** of the book are numbered (`\fn`); transcription notes carry an asterisk (`\ednote`).

## Transcription notes

The printed readings are kept; these places carry an asterisked note in the text:

| Location | As printed | Note |
|---|---|---|
| p. 8 | "a constant.0" | Stray character |
| Fig. 1.1 | curve f(x) from 5.5 to 8 | The graph of 6 + 2x + 3x² + 2x³, not of 6 + 2x + 3x² + 5x³ (Eqn. 1.3.11); drawn as printed |
| p. 17 | e^4.606... | ln 100 = 4.605... |
| Eqn. 1.4.17 | ends with "+" | The dots are missing |
| Problem 1.6.4 | (x'.t') | (x', t') |
| after Eqn. 2.1.11 | no number (2.1.12) | The book skips it |
| Eqn. 2.2.9 | upper limit v₂ | u₂ is meant |
| Problem 2.2.1 | 0 < x < π/2 | The condition is meant for θ |
| Problem 2.2.10 | no dt in the integral | |
| Section 2.3, first integral | limits x₁, x₂ | x₀, x are meant |
| Eqn. 3.1.16 | (Δy₋)² | (Δx₋)² is meant |
| Problem 4.2.3 | a_N | a_n is meant |
| p. 83 | "one part in 10⁶" | The next term is about one part in 10⁸ |
| p. 90, after Eqn. 5.2.7 | "satisfies Eqn. (5.1.1)" | Eqn. (5.1.3) is meant |
| Eqn. 6.1.29 | limit z → i | z → -i |
| after Eqn. 6.5.7 | dz' = re^{iθ'} | The factor i dθ' is missing |
| Summary of Ch. 6, N-th root | no i in the exponent | |
| Eqn. 7.1.20 | A'_y sin θ | A_y sin θ; the prime belongs to the next sentence |
| p. 155 | "non-coplanar vectors" | Vectors that are not parallel |
| p. 163 | arrows "counterclockwise" | Clockwise as seen from upstream |
| Definition 7.3 | i → ∞ | n → ∞ |
| Eqn. 7.4.22 | ε | ε₀ |
| before Eqn. 7.6.13 | curve y = x² to (π/4, π/4) | The curve does not pass through that point; the result is unaffected |
| Problem 7.6.9 | path through (0,1); equal values on y = x² and x = y² | (1,0) is meant; the values are 5/6 and 13/15 |
| Problem 7.6.11 | radius 2 | The end points belong to radius 1 |
| before Eqn. 7.7.1 | W in the second integral | W_x |
| p. 192 | stray small "s" | |
| Eqn. 7.11.4 | "charge leaving W" | V |
| p. 193 | r² sin θ dθ dφ | dr is missing |
| Problem 7.11.2 | r in the denominator | ρ |
| Eqn. 7.11.66 | plus sign | Minus sign |
| Summary of Ch. 7, de_r/dt | minus signs | Plus signs |
| p. 224 | "convert Cᵀ to Pᵀ" | Pᵀ to Cᵀ |
| Eqn. 9.2.4 | v₂ | w₂ |
| Eqn. 9.2.39 | bar of the first ket missing | |
| Problem 9.2.4 | "inequality" | Equality seems to be meant |
| Eqn. 9.5.19 | (r - 1)(r² + 1) | The determinant has the opposite sign; same roots |
| Eqns. 9.6.25, 9.6.26 | cos ω_I(t) | cos ω_I t |
| after Eqn. 9.6.47 | eigenvectors | Those at x = +√8; at -√8 the first components change sign |
| Eqn. 9.7.34 | the number is used twice | The first should be 9.7.33 |
| after Eqn. 9.7.50 | z = x - ik/2, "ik below" | z = x + ik/2, k/2 above; the result is unaffected |
| after Eqn. 9.7.68 | bar of the ket missing | |
| Eqn. 9.9.15 | no sum over l | |
| p. 306 | "dependent variable t" | Independent |
| Eqn. 10.2.26 and Summary of Ch. 10 | i in the exponent | It should not be there |
| p. 313 | 2 cosh t | 2 cosh 3t |
| Eqn. 10.4.11 | ω³ in the second series | ω² |
| Eqn. 10.4.28 | parenthesis never closed | |
| p. 323 | solutions for v | u |
| after Eqn. 10.5.57 | a_n | The u_n of the equation |
| Fig. 10.3 | overshoot before x = 0.5 cut off | Printed with too few points; recomputed from Eqn. 10.5.62 |
| Eqn. 10.5.63 | first u_r | u_l |
| Problem 10.5.9 | sinh(nπy/b) | sinh(nπy/a) |
| Problem 10.5.10 | 100/π | 400/π |
| Eqns. 10.5.78, 10.5.79 | 1/2π twice, then not at all | Once in each |
| before Eqn. 10.6.12 | Eqn. (10.6.8) | (10.6.9) |
| Summary of Ch. 10, membrane | ψ(x=0,yt) | Comma missing |
| Answer 1.6.1 | .0332224 (series), .0332222 (calculator) | The two are interchanged |
| Answer 4.3.1 (vi) | \|x\| > 1/2 | x > 1/2 (and x = 1/2) |
| Answer 7.6.14 | no component "in the plane" | Perpendicular to the plane |
| Answer 9.5.9 | eigenvectors for eigenvalue 2 of the first matrix | Not orthogonal |
| Answers 9.6.7, 10.2.8 (iv), 10.4.8 g | stray parenthesis; D used twice; mismatched bracket | |

Slips of spelling and punctuation are kept without a note.

About forty page numbers in the printed index are wrong, mostly by one or two pages; they are kept, so those links lead to the page the book names. Examples (printed, then actual): Heat equation 336, 337; Green's function method 344, 345; Homology 191, 190; Gradient in noncartesian coordinates 177, 171; Definite integral, limits 24, 34. The number 32 under "Integrals, lower limit of" is a blank page and has no link.

## Verification

- Page anchors run without a gap from book page 1 to 365 (apart from the blank pages). All numbers are present once and in order, except 2.1.12, which the book skips, and 9.7.34, which it uses twice: 1586 numbered equations, 332 problems, 47 figures. All links in the PDF have a target.
- The prose was compared word by word with the text layer of the scan, and the formulas by eye with enlarged page images. It has not been proofread a second time from beginning to end; small subscripts, primes and exponents are where a misreading is most likely.
- Every figure was set beside the scan. Curves, contour plots and surfaces of known functions are computed from the function with the printed ranges (Figs. 9.4-9.6, 10.1-10.4 among them). The surface of Fig. 7.5 has no formula in the book and was fitted to the mesh of the scan; the grey tones of the 3-D figures are close to the scan, not identical. Hand sketches were measured on the scan, with tangents, right angles and intersections made exact. Labels that touch a curve in the book were moved slightly.

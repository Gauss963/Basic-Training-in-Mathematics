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
| `figures/figC-NN.tex` | The figures, redrawn in TikZ, one `tikzpicture` per file |
| `cover/` | A4 cover; the PDF is included as a full page |

Not transcribed yet: Chapters 6-10, the Answers and the Index (their `\input` lines in `main.tex` are commented out). The printed contents are replaced by a generated table; the copyright page is left out.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan. Pages 32, 50 and 106 are blank and are not in the scan.
- **Equations** keep the printed numbers: `\eqn{1.2.3}`; `\er{1.2.3}` prints "(1.2.3)" and links to it. `\fr`, `\sr`, `\chr`, `\probr` do the same for figures, sections, chapters and problems. A reference to a chapter that is not transcribed yet is plain text and turns into a link later.
- **Problems and definitions:** `\begin{problem}{1.6.12}[Implicit Differentiation]`, `\begin{definition}{1.1}`; italic text, in which `\emph` gives upright words, as in the book.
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

Slips of spelling and punctuation are kept without a note.

## Verification

- Page anchors run without a gap from book page 1 to 105 (apart from the blank pages), and all numbers are present once and in order: equations 1.2.1-1.7.2, 2.1.1-2.2.28 (without 2.1.12), 3.1.1-3.2.56, 4.1.1-4.3.23 and 5.1.1-5.4.33; 86 problems; 19 figures.
- The prose was compared word by word with the text layer of the scan, and the formulas by eye with enlarged page images. It has not been proofread a second time from beginning to end; small subscripts, primes and exponents are where a misreading is most likely.
- Every figure was set beside the scan. Curves of known functions are computed from the function with the printed ranges. Hand sketches were measured on the scan, with tangents, right angles and intersections made exact. Labels that touch a curve in the book were moved slightly.

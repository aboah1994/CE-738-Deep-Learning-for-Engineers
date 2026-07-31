# CE 738 — Deep Learning for Engineers — Lecture Slides (LaTeX / Beamer)

NDSU-branded Beamer slide deck for all 15 weeks of CE 738. Each week is sized
for **two lecture meetings** (~36–42 slides), is grounded in the *Dive into Deep
Learning* (D2L) textbook, and includes **worked civil-engineering examples**
weighted toward **transportation** (with structures and water resources).
The full course deck (`main.tex`) is ~580 slides.

Every deck follows the same rhythm: learning objectives → Lecture A → Lecture B →
weekly summary, with gold-tagged "example" boxes for the CE worked problems.

## Files
- `main.tex` — master file; compiles **all 15 weeks** into one PDF.
- `Week01.tex` … `Week15.tex` — standalone wrappers; each compiles a **single** week.
- `content/week01.tex` … `week15.tex` — the actual slide content (frames).
- `beamerthemeNDSU.sty` — the custom NDSU green/gold Beamer theme.
- `ce738-common.sty` — shared packages, math macros, TikZ styles, code listing style.

## How to use in Overleaf
1. Create a new project → **Upload Project** → upload this whole `CE738_Slides` folder (or zip it first).
2. Set the **Main document**:
   - For the full course deck: `main.tex`.
   - For one lecture: e.g. `Week06.tex` (Menu → Main document → Week06.tex).
3. **Compiler: pdfLaTeX** (Menu → Settings → Compiler).
4. Click **Recompile**.

## Local build
```bash
pdflatex main.tex        # full deck
pdflatex Week06.tex      # single week
```

## Weekly map (from the CE 738 syllabus)
1. Introduction & Review
2. Fundamental Concepts I — Loss & Optimization
3. Fundamental Concepts II — Generalization & Regularization
4. Linear NNs, Softmax & Image Classification
5. Multilayer Perceptrons
6. Convolutional Neural Networks
7. Advanced CNN Backbones
8. Sequence Modeling I — RNN/LSTM/GRU & Translation
9. Physics-Informed Neural Networks I (Dr. Trung Le)
10. Physics-Informed Neural Networks II
11. Physics-Informed Neural Networks III
12. Attention & Transformers
13. Computer Vision I — Augmentation & Detection
14. Computer Vision II — R-CNN & Segmentation
15. Large Language Models & Vision-Language Models

## Customizing
- Colors live at the top of `beamerthemeNDSU.sty` (`NDSUgreen`, `NDSUgold`, …).
- Add a real NDSU logo by dropping `logo.png` in this folder and inserting
  `\logo{\includegraphics[height=0.8cm]{logo}}` in a wrapper or `main.tex`.
- Math shortcuts and diagram styles are in `ce738-common.sty`.

Reference text: Zhang, Lipton, Li & Smola, *Dive into Deep Learning*.

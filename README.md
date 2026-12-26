# PDF to LaTeX arXiv Compilation Benchmarks (Overleaf `pdfLaTeX`-Verified)

Open, reproducible benchmark samples showing real academic PDF-to-LaTeX conversions compiled cleanly with **TeX Live 2025 `pdfLaTeX`** (Overleaf's default compiler) and **Tectonic 0.17.0** — including multi-line variational equations, two-column layouts, tables, and automatically cropped figures (`images/`).

> Built and maintained by **[PDFtoLaTeXLab](https://pdftolatexlab.com)** — an academic [PDF to LaTeX converter](https://pdftolatexlab.com) with free 2-page compiled previews, Overleaf-ready `.zip` export (`main.tex` + `images/`), and one-time page packs starting at $4.99 (zero subscriptions).  
> **Developers & AI Agents:** Need a batch REST API or MCP server (Cursor / Claude Code / Overleaf workflows)? See [Early Access below](#rest-api--mcp-server-early-access) or open an Issue.

## 60-Second End-to-End Video Walkthrough (Overleaf `pdfLaTeX`, 0 Errors)

- **Full 60s 1080p Demo (DDPM + ResNet + Overleaf `.zip` Upload)**: [Watch on YouTube — PDF to LaTeX → Overleaf (.zip + Figures, 0 Errors)](https://www.youtube.com/watch?v=787xeF4P7QE)
- **29s Quick Summary (Shorts)**: [Watch on YouTube Shorts](https://youtube.com/shorts/WoJNzuA9G5Y)

## Why This Benchmark Exists

Most PDF-to-LaTeX demos only show raw `.tex` snippets that fail to compile when pasted into Overleaf because of:
1. Unescaped Unicode symbols (`α`, `≤`, `—`) that break `inputenc` under Overleaf's default `pdfLaTeX`;
2. Missing figures or hallucinated `\includegraphics{placeholder.png}` references;
3. Conference-specific or XeLaTeX-only packages (`fontspec`, `iclr2015.sty`) missing in a fresh Overleaf project;
4. Blank responses on well-known classic papers (e.g., ResNet, BERT, Adam) due to single-model recitation filters.

Every `.zip` package in this repository is pure ASCII `pdfLaTeX` and verified continuously via GitHub Actions with `pdflatex -interaction=nonstopmode -halt-on-error main.tex`.

---

## Visual Before / After Comparisons

### 1. Dense Multi-Line Math Equations — DDPM (arXiv:2006.11239, Page 2)

- Source package: [`samples/ddpm-p2/main.tex`](./samples/ddpm-p2/main.tex) | Overleaf-ready archive: [`ddpm_p2_overleaf_ready.zip`](./samples/ddpm-p2/ddpm_p2_overleaf_ready.zip)
- TeX Live 2025 `pdfLaTeX` result: **0 errors**, 2 pages (`116,221` bytes), 0 non-ASCII characters.

| Original arXiv PDF Page | Compiled LaTeX Output (`pdfLaTeX`) |
| :---: | :---: |
| ![DDPM original page](./samples/ddpm-p2/ddpm-before.png) | ![DDPM compiled output](./samples/ddpm-p2/ddpm-after.png) |

### 2. Two-Column Paper + Vector Architecture Figure — ResNet (arXiv:1512.03385, Page 4)

- Source package: [`samples/resnet-p4/main.tex`](./samples/resnet-p4/main.tex) + [`images/p4_fig1.png`](./samples/resnet-p4/images/p4_fig1.png) | Overleaf-ready archive: [`resnet_p4_overleaf_ready.zip`](./samples/resnet-p4/resnet_p4_overleaf_ready.zip)
- TeX Live 2025 `pdfLaTeX` result: **0 errors**, 3 pages (`191,923` bytes), cropped vector figure embedded cleanly.

| Original arXiv PDF Page | Compiled LaTeX Output (`pdfLaTeX`) |
| :---: | :---: |
| ![ResNet original page](./samples/resnet-p4/resnet-before.png) | ![ResNet compiled output](./samples/resnet-p4/resnet-after.png) |

---

## 10-Paper arXiv Compile Benchmark Summary

All 10 classic ML/math arXiv papers compiled to valid PDFs (`10/10 = 100%`) using our 3-tier pipeline (L1 Gemini 2.5 Flash + 1 syntax auto-repair → L2 local PyMuPDF hybrid & vector/raster figure cropping → L3 Qwen2.5-VL-72B visual fallback):

| arXiv ID | Paper | Layout / Math Challenge | Pipeline Path | Compile Result |
| :--- | :--- | :--- | :--- | :---: |
| `1312.6114` | VAE (p3) | Variational lower bound & KL equations | L1 Vision (1st pass) | ✅ Pass |
| `1406.2661` | GAN (p3) | Minimax integrals & theorem proofs | L1 Vision (1st pass) | ✅ Pass |
| `1609.02907` | GCN (p2) | Graph Laplacian matrix equations | L1 Vision (1st pass) | ✅ Pass |
| `1706.03762` | Transformer (p4) | Attention matrices, diagram, footnote math | L1 Vision (1st pass) | ✅ Pass |
| `2302.13971` | LLaMA (p3) | Two-column layout, hyperparameter table | L1 / L3 Visual | ✅ Pass |
| `2006.11239` | DDPM (p2) | Multi-line products, expectations, fractions | L1 / L3 + TeX Live `pdfLaTeX` | ✅ Pass |
| `2106.09685` | LoRA (p4) | Low-rank equations & wide tables | L1 Vision + auto-repair | ✅ Pass |
| `1412.6980` | Adam (p2) | Pseudocode algorithm & convergence bounds | Split / L2 Hybrid fallback | ✅ Pass |
| `1512.03385` | ResNet (p4) | Two-column + 34-layer vector diagram | L2 PyMuPDF + figure crop + `pdfLaTeX` | ✅ Pass |
| `1810.04805` | BERT (p5) | Two-column + large benchmark tables | L2 PyMuPDF Hybrid fallback | ✅ Pass |

---

## Reproduce Locally or Upload to Overleaf

1. Download either [`ddpm_p2_overleaf_ready.zip`](./samples/ddpm-p2/ddpm_p2_overleaf_ready.zip) or [`resnet_p4_overleaf_ready.zip`](./samples/resnet-p4/resnet_p4_overleaf_ready.zip).
2. In **Overleaf**, click **New Project → Upload Project** and upload the `.zip` (keep the default **`pdfLaTeX`** compiler — no manual compiler switching required).
3. Or verify locally with TeX Live:
   ```bash
   cd samples/resnet-p4
   pdflatex -interaction=nonstopmode -halt-on-error main.tex
   ```

---

## Related Online Academic Tools

- **[PDF to LaTeX Converter](https://pdftolatexlab.com)** — Upload any PDF up to 50 pages, preview the first 2 compiled pages free without signing up, and export Overleaf-ready `.zip` archives.
- **[LaTeX to Word Converter (.tex → .docx)](https://pdftolatexlab.com/latex-to-word)** — Convert `.tex` manuscripts into clean editable Microsoft Word files online.
- **[LaTeX to PDF Compiler Online](https://pdftolatexlab.com/latex-to-pdf)** — Compile `.tex` code into a typeset PDF in seconds with zero TeX Live installation.

---

## REST API & MCP Server (Early Access)

We are evaluating a **batch REST API** and an **MCP Server** (for Cursor, Claude Code, and automated academic paper pipelines) backed by the same sandboxed `pdfLaTeX` / Tectonic verification container.

- **Interested in early access or batch conversion?** Open a GitHub Issue describing your workflow (e.g., arXiv batch conversion, Cursor/Claude MCP, volume/month) or email `support@pdftolatexlab.com` with subject `API / MCP Early Access`.

# Tube Cutting Optimization

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![PDF](https://img.shields.io/badge/PDF-096B66?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/tube-cutting-optimization/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Local Python command-line tool for allocating tube cuts by length and raw material, estimating leftover length and material waste, and producing a PDF cutting report.

## Visual demonstration

![PDF cutting report for three cuts in one 6,000 mm tube](docs/demo-preview.jpg)

The generated PDF assigns 2,500, 2,000 and 1,000 mm cuts to one 6,000 mm tube. The remaining 500 mm correspond to 0.49 kg for the selected sample material, before saw kerf.

## Worked example

Yield depends on length and material. Consider a 6,000 mm bar and cuts of 2,500, 2,000 and 1,000 mm, ignoring saw kerf.

| Scenario | How to read it |
| --- | --- |
| All cuts use one material | The cuts total 5,500 mm and leave 500 mm. |
| The 1,000 mm cut needs another material | The first bar has 1,500 mm left. The final cut needs a separate compatible bar. |

## How do I read a cutting plan?

1. Enter available stock lengths in millimeters. Specify the length, quantity and material code for each requested cut.
2. The program assigns cuts sequentially and keeps one material per tube. Review the assigned cuts and remaining length for each bar in the PDF.
3. Compare leftovers by material. Equal lengths can have different weights. Check saw kerf and setup losses before manufacturing.

## Workflow

```mermaid
flowchart TD
    A["Lengths"] --> D["Allocation"]
    B["Cuts"] --> D
    C["Material"] --> D
    D --> E["Leftover length"]
    E --> F["Estimated weight"]
    E --> G["PDF"]
    F --> G
```

**Explore the code** · [Corte-de-Tubos.py](Corte-de-Tubos.py)

## Features

- Manual stock-length, cut-length, quantity and material entry in millimeters.
- Sequential allocation grouped by material code, retaining a single material per tube.
- Leftover-length and estimated waste-weight reporting by material; generated PDF.

## Technology stack

Python, fpdf and a local material/weight dictionary.

## Installation and usage

Python 3.8+ as documented. Run:

```bash
python -m pip install -r requirements.txt
python Corte-de-Tubos.py
```

Press Enter on an empty length input to finish each entry stage. `Tubos-para-Cortar.xlsx` is a reference worksheet, not an automatically imported dataset. The PDF is saved in the working directory as `Relatório_Corte_Tubos_DD-MM-YYYY.pdf`.

## Data, security and limitations

The current sequential heuristic is not proof of a globally optimal cutting plan. The material dictionary `materia_prima_pesos` defines weight per millimeter. The model reuses tube-length options without tracking stock quantities; unspecified materials have no estimated waste weight, and kerf/setup losses are not configurable. Review results before production use. Keep actual material data outside Git; older removed files are subject to history review.

## Project documentation

[Main script](Corte-de-Tubos.py) · [Reference worksheet](Tubos-para-Cortar.xlsx) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)

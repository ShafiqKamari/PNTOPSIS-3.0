# PNTOPSISForge

PNTOPSISForge is a Streamlit-based decision support system for ranking alternatives using **Pythagorean Neutrosophic TOPSIS (PNTOPSIS)**.

## Features
- Upload **Excel/CSV** decision matrix (crisp scores) or use manual input grid
- Detect or manually set **Benefit/Cost** criteria types
- Choose **Equal** or **Manual** weights (warning if sum != 1)
- Convert crisp scores to **Pythagorean neutrosophic triplets** using 5/7/9/11-point linguistic tables
- Compute ranking using **FIQ**, **PN-Euclidean**, or **PN-Hamming** distance
- Optional sensitivity analysis: compare rankings across all three distances
- Export results to **Excel** and a summary **PDF** report

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

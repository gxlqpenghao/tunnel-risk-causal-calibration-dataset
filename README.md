# Literature Calibration Dataset for Multiscale Tunnel Construction Risk Assessment

This repository provides the curated literature–engineering calibration dataset supporting the manuscript:

> **Multiscale tunnel construction risk assessment with structural evidence weighting and conflict-adaptive fusion**  
> Hao Peng, Guanxian Song, Nenghao Huang, Menglong Zhu, Menglan Wu, Ming Liang*, Weiwei Xie, Bo Yu, Zengxin Ye, Lianghua Xian, Tang Liu

## Repository Contents

Only three files are included to keep data access concise and transparent:

- `tunnel_risk_calibration_corpus_307_86.xlsx` — Fully English, sanitized two-sheet calibration workbook:
  - **`samples_307`** (307 records × 47 columns): Normalized engineering and section-level tunnel risk records used to calibrate the four recursive structural equation models—design overall risk (`R1`, 68 records), face collapse (`R3`, 78 records), water and mud inrush (`R4`, 91 records), and large deformation (`R5`, 70 records). Includes traceable metadata (`Record_ID`, `Source_ID`, `Project_or_Tunnel`, `Assessment_Scale`, `Risk_Context`, `Assessment_Object`, `Unified_Risk_Grade_I_IV`, `Source_Locator`) and 39 coded indicator columns (`D01`–`D16`, `S01`–`S03`, `F01`–`F04`, `FC01`–`FC07`, `FW01`–`FW05`, `FL01`–`FL09`) matching Table 1 of the manuscript.
  - **`sources_86`** (86 sources × 7 columns): English bibliographic provenance table (`SRC-001` through `SRC-086`) linking each record in `samples_307` to its translated/official English title, authors, publication year, journal or degree thesis venue, DOI/link, and extracted record count.
- `README.md` — Dataset overview and schema notes.
- `LICENSE` — Creative Commons Attribution 4.0 International (CC BY 4.0) notice.

## Scope & Confidentiality Note

- This dataset contains **only** the literature-derived calibration corpus used to parameterize the four engineering-constrained recursive structural equation models described in Section 3 of the manuscript.
- Project-derived Xichang Tunnel pre-event records (summarized in Table 7 of the manuscript) are governed by project confidentiality agreements and are not included in this public repository; access inquiries may be directed to the corresponding author (`csuliangming@csu.edu.cn`).

## Contact

- Corresponding author: Ming Liang (`csuliangming@csu.edu.cn`)
- First author: Hao Peng (`gxlqpenghao@gmail.com`)

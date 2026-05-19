# Data

Raw data files are not included in this repository due to UN Comtrade terms of use.  
This folder should contain four CSV files before running the notebook.

---

## Required Files

### 1. `India_imports.csv`
**Source:** UN Comtrade — https://comtradeplus.un.org  
**What it is:** India bilateral import rows for 15 critical mineral HS codes, 2018–2024  
**Rows:** ~2,941  
**How to download:**
- Reporter: India (699)
- Trade flow: Import (M)
- HS codes: 2504, 2602, 2610, 2615, 2804, 2805, 2822, 2825, 2836, 7502, 7503, 8103, 8105, 8111, 8112
- Years: 2018, 2019, 2020, 2021, 2022, 2023, 2024
- Partner: All
- Export as CSV (standard Comtrade layout)

---

### 2. `Machinery.csv`
**Source:** UN Comtrade — https://comtradeplus.un.org  
**What it is:** India bilateral import rows for semiconductor fabrication equipment (HS 8486 and sub-codes), 2018–2024  
**Rows:** ~812  
**How to download:**
- Reporter: India (699)
- Trade flow: Import (M)
- HS codes: 8486, 848610, 848620, 848630, 848640, 848649, 848650, 848660, 848690
- Years: 2018–2024
- Partner: All
- Export as CSV

> **Note:** This file has a confirmed 1-column rightward shift from Comtrade's export format. The notebook handles this automatically via explicit column remapping — do not manually reformat.

---

### 3. `Top_20_importers.csv`
**Source:** UN Comtrade — https://comtradeplus.un.org  
**What it is:** 20 major economy reporters importing 5 HS codes, 2018–2024. Used as ML training panel (21 countries including India)  
**Rows:** ~10,784  
**Reporters (20 countries):**
Australia, Belgium, Brazil, Canada, China, France, Germany, Japan, South Korea, Mexico, Netherlands, Poland, Singapore, South Africa, Spain, Taiwan, Thailand, United Kingdom, United States, Vietnam

**HS codes:** 2805, 2836, 8103, 8105, 8112  
**Years:** 2018–2024  
**How to download:** Same Comtrade interface, select all 20 reporters + the 5 HS codes above

---

### 4. `Import_dependency.csv`
**Source:** Ministry of Mines, Government of India (2020 Critical Minerals Report)  
**What it is:** India's import dependency percentage for 15 critical minerals (GoI 2020 official anchor values)  
**Rows:** 15  
**Columns:** `Sl_No`, `Critical_Mineral`, `Import_Dependency_%_2020`, `Major_Import_Sources_2020`, `HS_Chapter`, `Practical_HS_Code(s)`, `What_It_Covers`

**Direct source:**  
Ministry of Mines, GoI — *Critical Minerals for India* (2023)  
https://mines.gov.in/writereaddata/UploadFile/CriticalMinerals11082023.pdf  

The import dependency values used in the notebook are on page 14–18 of this report.

---

## File Placement

After downloading, place all four files directly in this `data/` folder:

```
data/
├── India_imports.csv
├── Machinery.csv
├── Top_20_importers.csv
├── Import_dependency.csv
└── README.md          ← this file
```

The notebook reads them as:
```python
DATA = "../data"
india_raw = pd.read_csv(f'{DATA}/India_imports.csv', encoding='latin1', low_memory=False)
mach_raw  = pd.read_csv(f'{DATA}/Machinery.csv',     encoding='latin1', low_memory=False)
glob_raw  = pd.read_csv(f'{DATA}/Top_20_importers.csv', encoding='latin1', low_memory=False)
dep_raw   = pd.read_csv(f'{DATA}/Import_dependency.csv', encoding='latin1')
```

`encoding='latin1'` is required — Comtrade exports contain non-UTF-8 country name characters.

This project applies machine learning regression models to predict the Ultimate Tensile Strength (UTS) of
carbon fibre-reinforced thermoplastic composites from experimental tensile test data.

Dataset

Lazarev, M. et al. (2026). Database of tensile test results of carbon fibers impregnated with thermoplastic polymer. Scientific Data, 13:1003. DOI: 10.1038/s41597-026-07333-w
Data: doi.org/10.5281/zenodo.15502428

Experimental tensile test results of Toray T700SC carbon fibres impregnated with Polysulfone (PSU) at three matrix concentrations (20%, 30%, 40% wt.), 
comprising 663 specimens across varying manufacturing conditions.

| Feature | Description | Unit |
|---|---|---|
| `E_GPa` | Young's Modulus | GPa |
| `dL_pct` | Elongation at break | % |
| `Fiber_conc_pct` | Fibre concentration | wt.% |
| `Diameter_mm` | Specimen diameter | mm |
| `m_mg` | Specimen mass | mg |
| `PSU_conc_pct` | PSU solution concentration | wt.% |
| `Character_enc` | Failure type (encoded) | — |
| `Place_enc` | Failure area (encoded) | — |
| `Spot_enc` | Failure location (encoded) | — |
| **`UTS_MPa`** | **Ultimate Tensile Strength (Target)** | **MPa** |

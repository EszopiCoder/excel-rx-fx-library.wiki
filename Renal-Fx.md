## Creatinine Clearance (CrCl)
**Function**
- `Rx_CrCl_CG(Age,Weight,sCr,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Cockcroft-Gault | CrCl = ((140 - Age) * Weight) / (72 * sCr) * 0.85 (if female) |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Age` | Number | Yes | Age in years. |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `sCr` | Number | Yes | Serum creatinine in mg/dL. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | CrCl in mL/min. |

**Notes**
- Not validated in pediatric patients (<18 years old)
- Do not use if patient's renal function is unstable (e.g. acute kidney injury)
- If serum creatinine <1.0 mg/dL and patient has low muscle mass, consider adjusting the serum creatinine to 1 mg/dL
- If patient is obese (patient’s actual weight is 20-30% over his or her ideal body weight), use adjusted body weight

**References**
- [Cockcroft DW, Gault MH. Prediction of creatinine clearance from serum creatinine. Nephron 1976;16(1):31-41](https://www.ncbi.nlm.nih.gov/pubmed/1244564)

## Estimated Glomerular Filtration Rate (eGFR)
**Functions**
- `Rx_GFR_MDRD(Age,sCr,Female,Black)`
- `Rx_GFR_CKDEPI(Age,sCr,Female,Black)`

**Equations**

| Name | Equation |
| --- | --- |
| MDRD | eGFR = 175 * sCr<sup>-1.154</sup> * Age<sup>-0.203</sup> * 0.742 (if female) * 1.212 (if black) |
| CKDEPI | eGFR = 141 * min(sCr/k, 1)<sup>a</sup> * max(sCr/k, 1)<sup>-1.209</sup> * 0.993<sup>Age</sup> * 1.018 (if female) * 1.159 (if black) |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Age` | Number | Yes | Age in years. |
| `sCr` | Number | Yes | Serum creatinine in mg/dL. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Black` | Boolean | Yes | Race. [True=Black; False=Non-black] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | eGFR in mL/min/1.73m<sup>2</sup>. |

**Interpretation**
| Stage | Description | GFR | % of Kidney Function |
| --- | --- | --- | --- |
| Stage 1 | Kidney damage with **normal** kidney function | >90 | 90-100 |
| Stage 2 | Kidney damage with **mild loss** of kidney function | 60-89 | 60-89 |
| Stage 3a | **Mild to moderate** loss of kidney function | 45-59 | 45-59 |
| Stage 3b | **Moderate to severe** loss of kidney function | 30-44 | 30-44 |
| Stage 4 | **Severe** loss of kidney function | 15-29 | 15-29 |
| Stage 5 | Kidney **failure** | <15 | <15 |

**Notes**
- [National Kidney Foundation](https://www.kidney.org/atoz/content/gfr)

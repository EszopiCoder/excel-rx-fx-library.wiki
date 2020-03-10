## Creatinine Clearance (CrCl)
**Function**
- `Rx_CrCl_CG(Age,Weight,sCr,Female,[Metric])`
- `Rx_CrCl_SC(Age,Height,Weight,sCr,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Cockcroft-Gault | CrCl = ((140 - Age) * Weight) / (72 * sCr) * 0.85 (if female) |
| Salazar-Corcoran (Male) | CrCl = (137 - Age) * [(0.285 * (Weight in kg)) + (12.1 * (Height in m)<sup>2</sup>] / (51 * sCr) |
| Salazar-Corcoran (Female) | CrCl = (146 - Age) * [(0.287 * (Weight in kg)) + (9.74 * (Height in m)<sup>2</sup>] / (60 * sCr) |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Age` | Number | Yes | Age in years. |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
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
- If patient is obese (patient’s actual weight is 20-30% over his or her ideal body weight), use adjusted body weight for the Cockcroft-Gault equation
- The Salazar-Corcoron equation was designed to estimate creatinine clearance in obese patients

**References**
- [Cockcroft DW, Gault MH. Prediction of creatinine clearance from serum creatinine. *Nephron*. 1976;16(1):31-41](https://www.ncbi.nlm.nih.gov/pubmed/1244564)
- [Salazar DE, Corcoran GB. Predicting creatinine clearance and renal drug clearance in obese patients from estimated fat-free body mass. *Am J Med*. 1988;84:1053-60.](https://www.ncbi.nlm.nih.gov/pubmed/3376975)

## Estimated Glomerular Filtration Rate (eGFR)
**Functions**
- `Rx_GFR_MDRD(Age,sCr,Female,Black)`
- `Rx_GFR_CKDEPI(Age,sCr,Female,Black)`

**Equations**

| Name | Equation |
| --- | --- |
| MDRD (2006) | eGFR = 175 * sCr<sup>-1.154</sup> * Age<sup>-0.203</sup> * 0.742 (if female) * 1.212 (if black) |
| CKDEPI (2009) | eGFR = 141 * min(sCr/k, 1)<sup>a</sup> * max(sCr/k, 1)<sup>-1.209</sup> * 0.993<sup>Age</sup> * 1.018 (if female) * 1.159 (if black) |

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
- Both equations provide eGFR values that are normalized to a BSA of 1.73 m<sup>2</sup>
- Consider converting eGFR (in mL/min/1.73m<sup>2</sup>) to actual eGFR (in mL/min) if patient is very small or very large 
- Actual eGFR (in mL/min) = eGFR * BSA / 1.73

**References**
- [Levey AS, Coresh J, Greene T, et al. Using standardized serum creatinine values in the modification of diet in renal disease study equation for estimating glomerular filtration rate. *Ann Intern Med*. 2006;145(4):247-254.](https://www.ncbi.nlm.nih.gov/pubmed/16908915)
- [Levey et al. A New Equation to Estimate Glomerular Filtration Rate. *Ann Intern Med*. 2009;150:604-612.](https://www.ncbi.nlm.nih.gov/pubmed/19414839)
- [National Kidney Foundation](https://www.kidney.org/atoz/content/gfr)

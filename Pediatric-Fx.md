## Adjusted Age (Corrected Age)
**Function**
- `Rx_PEDS_AdjAge(Age,GA)`

**Equation**
- AdjAge = (Chronological Age) - [(40 - GA) / 4]

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `AgeMos` | number | Yes | Age in **months**. |
| `GA` | number | Yes | Gestational age: Age from date of mother's first day of last menstrual period to date of birth in weeks. |

**Returns**

| Type | Notes |
| --- | --- |
| Number | AdjAge in months |

**Notes**
- Should only be used if the baby's chronological age is less than 3 years old
- To calculate GA, use the following Excel formula: `=DATEDIF("[1st day of last menstrual period]","[Date of Birth]","d")/7`

## Estimated Glomerular Filtration Rate (eGFR)
**Function**
- `Rx_PEDS_GFR_BS(Height,sCr,[Metric])`

**Equation**

| Name | Equation |
| --- | --- |
| Bedside-Schwartz (BS) | eGFR = 0.413 * Height / sCr |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `sCr` | Number | Yes | Serum creatinine in mg/dL. |
| `Metric` | Boolean | No | Measurement units of height. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | eGFR in mL/min/1.73m<sup>2</sup> |

**Notes**
- For use in children 1-18 years old
- Equations provide eGFR values that are normalized to a BSA of 1.73 m<sup>2</sup>
- Consider converting eGFR (in mL/min/1.73m<sup>2</sup>) to actual eGFR (in mL/min) if patient is very small or very large 
- Actual eGFR (in mL/min) = eGFR * BSA / 1.73

**References**
- [Schwartz GJ and Work DF. Measurement and estimation of GFR in children and adolescents. J Am Soc Nephrol. 2009; Nov; 4(11): 1832-643.](https://www.ncbi.nlm.nih.gov/pubmed/19820136)

## Growth Chart Percentiles
**Functions**
| Chart | Age Range | Function Name |
| --- | --- | --- |
| Length-for-age | 0 to 36 months | `Rx_PEDS_LenAgeInf(Height,AgeMos,Female)` |
| Weight-for-age | 0 to 36 months | `Rx_PEDS_WtAgeInf(Weight,AgeMos,Female)` |
| Head circumference-for-age | 0 to 36 months | `Rx_PEDS_HcAgeInf(HC,AgeMos,Female)` |
| Weight-for-length | 0 to 36 months | `Rx_PEDS_WtLenInf(Weight,Height,Female)` |
| Stature-for-age | 2 to 20 years | `Rx_PEDS_StatAge(Height,AgeMos,Female)` |
| Weight-for-age | 2 to 20 years | `Rx_PEDS_WtAge(Weight,AgeMos,Female)` |
| BMI-for-age | 2 to 20 years | `Rx_PEDS_BmiAge(BMI,AgeMos,Female)` |
| Weight-for-stature | 2 to 5 years | `Rx_PEDS_WtStat(Weight,Height,Female)` |

**Equation**
- Z = [(Value / M)<sup>L</sup> - 1] / (L * S)

**Parameters**
| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `AgeMos` | Single | Yes | Age in **months**; must be in increments of 0.5 |
| `Height` | Single | Yes | Height/Length/Stature in centimeters. |
| `Weight` | Single | Yes | Weight in kilograms. |
| `BMI` | Single | Yes | BMI in kg/m<sup>2</sup>. |
| `HC` | Single | Yes | Head circumference in centimeters. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | Percentile in % |

**Notes**
- Not all parameters are used for all functions.
- For functions `Rx_PEDS_LenAgeInf()` and `Rx_PEDS_WtLenInf()`, the `Height` parameter must be measured with recumbent height (infant height is measured while lying down)
- For functions `Rx_PEDS_WtLenInf()` and `Rx_PEDS_WtStat()`, the `Height` parameter must be entered in increments of 0.5

**References**
- [CDC Growth Charts](https://www.cdc.gov/growthcharts/clinical_charts.htm)
- [CDC Percentile Data Files with LMS Values](https://www.cdc.gov/growthcharts/percentile_data_files.htm)
- [Cole TJ, Bellizzi MC, Flegal KM, Dietz WH. Establishing a standard definition for child overweight and obesity worldwide: international survey. BMJ. 2000;320(7244):1240‐1243. doi:10.1136/bmj.320.7244.1240](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC27365/)
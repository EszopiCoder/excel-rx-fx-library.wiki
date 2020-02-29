## Body Mass Index (BMI)
**Function**
- `Rx_BMI(Height,Weight,[Metric])`


**Equation**
- BMI = (Weight in kg) / (Height in m)<sup>2</sup>

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | BMI in kg/m<sup>2</sup>. |

**Interpretation**

| BMI | Weight Status |
| --- | --- |
| Below 18.5 | Underweight |
| 18.5-24.9 | Normal or Healthy Weight |
| 25.0-29.9 | Overweight |
| 30.0 and Above | Obese |

**References**
- [Keys A, Fidanza F, Karvonen MJ, et al. Indices of relative weight and obesity. *J Chronic Dis*. 1972;25:329-43.](https://www.ncbi.nlm.nih.gov/pubmed/4650929)
- [Centers for Disease Control and Prevention (CDC)](https://www.cdc.gov/healthyweight/assessing/bmi/adult_bmi/index.html)

## Body Surface Area (BSA)
**Functions**
- `Rx_BSA_DuBois(Height,Weight,[Metric])`
- `Rx_BSA_Mosteller(Height,Weight,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Du Bois | BSA = 0.007184 * (Weight in kg)<sup>0.425</sup> * (Height in cm)<sup>0.725</sup> |
| Mosteller |  BSA = [(Height in cm) * (Weight in kg)]<sup>0.5</sup> / 60 |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | BSA in m<sup>2</sup>. |

**References**
- [Du Bois D, Du Bois EF. Clinical calorimetry. Tenth paper. A formula to estimate the approximate surface area if height and weight be known. *Arch Intern Med*. 1916;17:863.](https://www.ncbi.nlm.nih.gov/pubmed/2520314)
- [Mosteller RD. Simplified calculation of body-surface area. *N Engl J Med*. 1987;317:1098.](https://www.ncbi.nlm.nih.gov/pubmed/3657876)

## Ideal Body Weight (IBW)
**Function**
- `Rx_IBW_Devine(Height,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Devine (Male) | IBW = 50kg + 2.3kg for each inch above/below 60 inches |
| Devine (Female) | IBW = 45.5kg + 2.3kg for each inch above/below 60 inches |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Metric` | Boolean | No | Measurement units of height. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | IBW in kilograms. |

## Adjusted Body Weight (AdjBW)
**Function**
- `Rx_AdjBW_Devine(Height,Weight,Female,[Metric])`


**Equation**
- AdjBW = IBW + 0.4 * (Actual Body Weight - IBW)

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | AdjBW in kilograms. |

## Lean Body Weight (LBW)
**Function**
- `Rx_LBW(Height,Weight,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| LBW (Male) | LBW = [9270 * (Weight in kg)] / [6680 + (216 * BMI)] |
| LBW (Female) | LBW = [9270 * (Weight in kg)] / [8780 + (244 * BMI)] |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | LBW in kilograms. |

## Ideal Body Weight (IBW) Under 60 Inches
**Functions**
- `Rx_IBW_Baseline(Height,Female,[Metric])`
- `Rx_IBW_BMI(Height,Female,[Metric])`
- `Rx_IBW_Hume(Height,Weight,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Baseline (Male) | IBW = 50kg - 0.833kg for each inch below 60 inches |
| Baseline (Female) | IBW = 45.5kg - 0.758kg for each inch below 60 inches |
| BMI (Male) | IBW = 50 * [(Height in cm) / 152.4]<sup>2</sup> |
| BMI (Female) | IBW = 45.5 * [(Height in cm) / 152.4]<sup>2</sup> |
| Hume (Male) | IBW = [0.3281 * (Weight in kg)] + [0.33939 * (Height in cm)] - 29.5336 |
| Hume (Female) | IBW = [0.29569 * (Weight in kg)] + [0.41813 * (Height in cm)] - 43.2933 |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `Height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `Weight` | Number | Yes | Weight in kilograms or pounds. |
| `Female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `Metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | IBW in kilograms. |
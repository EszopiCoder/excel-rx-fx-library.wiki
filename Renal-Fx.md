## Creatinine Clearance (CrCl)
**Function**
- `RX_CRCL_CG(age,weight,sCr,female,[metric])`


**Equation**
- CrCl = ((140 - Age) * Weight) / (72 * sCr) * 0.85 (if female)

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `age` | Number | Yes | Age in years. |
| `weight` | Number | Yes | Weight in kilograms or pounds. |
| `sCr` | Number | Yes | Serum creatinine in mg/dL. |
| `female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | CrCl in mL/min. |

## Estimated Glomerular Filtration Rate (eGFR)
**Functions**
- `RX_GFR_MDRD(age,sCr,female,black)`
- `RX_GFR_CKDEPI(age,sCr,female,black)`

**Equations**

| Name | Equation |
| --- | --- |
| MDRD | eGFR = 175 * sCr<sup>-1.154</sup> * Age<sup>-0.203</sup> * 0.742 (if female) * 1.212 (if black) |
| CKDEPI | eGFR = 141 * min(sCr/k, 1)<sup>a</sup> * max(sCr/k, 1)<sup>-1.209</sup> * 0.993<sup>Age</sup> * 1.018 (if female) * 1.159 (if black) |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `age` | Number | Yes | Age in years. |
| `sCr` | Number | Yes | Serum creatinine in mg/dL. |
| `female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `black` | Boolean | Yes | Race. [True=Black; False=Non-black] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | eGFR in mL/min/1.73m<sup>2</sup>. |

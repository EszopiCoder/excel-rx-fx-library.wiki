## Body Mass Index (BMI)
**Function**
- `RX_BMI(Height,Weight,[Metric])`


**Equation**
- BMI = Weight / Height<sup>2</sup>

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

## Body Surface Area (BSA)
**Functions**
- `RX_BSA_DUBOIS(Height,Weight,[Metric])`
- `RX_BSA_MOSTELLER(Height,Weight,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Du Bois | BSA = 0.007184 * Weight<sup>0.425</sup> * Height<sup>0.725</sup> |
| Mosteller |  BSA = (Height * Weight)<sup>0.5</sup> / 60 |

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

## Ideal Body Weight (IBW)
**Function**
- `RX_IBW_DEVINE(Height,Female,[Metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Devine (male) | IBW = 50kg + 2.3kg for each inch above 60 inches |
| Devine (female) | IBW = 45.5kg + 2.3kg for each inch above 60 inches |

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
- `RX_ADJBW(Height,Weight,Female,[Metric])`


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

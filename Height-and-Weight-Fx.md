## Body Mass Index (BMI)
**Function**
- `RX_BMI(height,weight,[metric])`


**Equation**
- BMI = Weight / Height<sup>2</sup>

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `weight` | Number | Yes | Weight in kilograms or pounds. |
| `metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | BMI in kg/m<sup>2</sup>. |

## Body Surface Area (BSA)
**Functions**
- `RX_BSA_DUBOIS(height,weight,[metric])`
- `RX_BSA_MOSTELLER(height,weight,[metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Du Bois | BSA = 0.007184 * Weight<sup>0.425</sup> * Height<sup>0.725</sup> |
| Mosteller |  BSA = (Height * Weight)<sup>0.5</sup> / 60 |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `weight` | Number | Yes | Weight in kilograms or pounds. |
| `metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | BSA in m<sup>2</sup>. |

## Ideal Body Weight (IBW)
**Function**
- `RX_IBW_DEVINE(height,female,[metric])`


**Equations**

| Name | Equation |
| --- | --- |
| Devine (male) | IBW = 50kg + 2.3kg for each inch above 60 inches |
| Devine (female) | IBW = 45.5kg + 2.3kg for each inch above 60 inches |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `metric` | Boolean | No | Measurement units of height. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | IBW in kilograms. |

## Adjusted Body Weight (AdjBW)
**Function**
- `RX_ADJBW(height,weight,female,[metric])`


**Equation**
- AdjBW = IBW + 0.4 * (Actual Body Weight - IBW)

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `height` | String | Yes | Height in centimeters or inches. Height in inches may be formatted as 5'10". |
| `weight` | Number | Yes | Weight in kilograms or pounds. |
| `female` | Boolean | Yes | Sex. [True=Female; False=Male] |
| `metric` | Boolean | No | Measurement units of height and weight. [True=Metric (Default); False=US] |

**Returns**

| Type | Notes |
| --- | --- |
| Number | AdjBW in kilograms. |

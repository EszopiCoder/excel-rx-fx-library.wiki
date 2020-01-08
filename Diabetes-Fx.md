## Correction Factor (CF) Dosing
**Function**
- `Rx_DM_CF(TDD,Actual,[Target],[Rapid])`


**Equations**

| Name | Equation |
| --- | --- |
| Insulin Sensitivity (Rapid) | IS = 1800 / Total Daily Dose |
| Insulin Sensitivity (Regular) | IS = 1500 / Total Daily Dose |
| Correction Factor Dosing | CF = (Actual Blood Glucose - Target Blood Glucose) / IS |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `TDD` | Number | Yes | Total daily dose (basal+bolus) in units. |
| `Actual` | Number | Yes | Actual blood glucose level before meal in mg/dL. |
| `Target` | Number | No | Target blood glucose level in mg/dL. (Default: 140 mg/dL) |
| `Rapid` | Boolean | No | Type of insulin. [TRUE=Rapid (Default) or FALSE=Regular] |

**Returns**


*Note: Add CF dose to meal time dose.*

| Type | Notes |
| --- | --- |
| Number | CF dose in units. |

**Types of Insulin**


*Note: Regular is also known as short-acting*

| Generic | Brand | Type |
| --- | --- | --- |
| Aspart | Novolog<sup>&reg;</sup> | Rapid |
| Lispro | Humalog<sup>&reg;</sup> | Rapid |
| Glulisine | Apidra<sup>&reg;</sup> | Rapid |
| N/A | Humulin R<sup>&reg;</sup> | Regular |
| N/A | Novolin R<sup>&reg;</sup> | Regular |

## Carbohydrate Counting (CC) Dosing
**Function**
- `Rx_DM_CC(TDD,Carbs)`


**Equations**

| Name | Equation |
| --- | --- |
| Carb:Insulin Ratio | C:I = 500 / Total Daily Dose |
| Carb Counting Dose | CC = Carbs / C:I |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `TDD` | Number | Yes | Total daily dose (basal+bolus) in units. |
| `Carbs` | Number | Yes | Meal carbohydrates in grams. |

**Returns**


*Note: Add CC dose to meal time dose.*

| Type | Notes |
| --- | --- |
| Number | CC dose in units. |

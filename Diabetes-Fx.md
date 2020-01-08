## Correction Factor (CF) Dosing
**Function**
- `RX_DM_CF(TDD,actual,[target],[rapid])`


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
| `actual` | Number | Yes | Actual blood glucose level before meal in mg/dL. |
| `target` | Number | No | Target blood glucose level in mg/dL. (Default: 140 mg/dL) |
| `rapid` | Boolean | No | Type of insulin. [TRUE=Rapid (Default) or FALSE=Regular] |

**Returns**


*Note: Add CF dose to meal time dose.*

| Type | Notes |
| --- | --- |
| Number | CF dose in units. |

**Types of Insulin**


*Note: Regular is also known as short-acting*

| Generic | Brand | Type |
| --- | --- | --- |
| Aspart | Novolog | Rapid |
| Lispro | Humalog | Rapid |
| Glulisine | Apidra | Rapid |
| N/A | Humulin R | Regular |
| N/A | Novolin R | Regular |

## Carbohydrate Counting (CC) Dosing
**Function**
- `RX_DM_CC(TDD,carbs)`


**Equations**

| Name | Equation |
| --- | --- |
| Carb:Insulin Ratio | C:I = 500 / Total Daily Dose |
| Carb Counting Dose | CC = Carbs / C:I |

**Parameters**

| Name | Type | Required | Notes |
| --- | --- | --- | --- |
| `TDD` | Number | Yes | Total daily dose (basal+bolus) in units. |
| `carbs` | Number | Yes | Meal carbohydrates in grams. |

**Returns**


*Note: Add CC dose to meal time dose.*

| Type | Notes |
| --- | --- |
| Number | CC dose in units. |

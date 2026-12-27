# Residential Energy Dashboard

A Power BI dashboard that shows how one Malaysian household uses electricity, and why a small increase in use can raise the bill sharply.

![Dashboard](dashboard.png)

## Key findings

- **Crossing 350, 400 or 450 kWh in a month adds about RM10 to RM15 to the bill.** The energy efficiency incentive drops to a lower rate, and that rate applies to every unit used, not only the extra ones.
- **7 of 17 months went above the 400 kWh target.**
- **Using the air-conditioner one hour less a day and switching the water dispenser off for 8 hours could save about RM21 a month.** This is an estimate for a typical 417 kWh month.

## What the dashboard does

- Tracks monthly electricity use (kWh) and bills (RM) from August 2025 to December 2026
- Highlights months above a 400 kWh target
- Estimates use by appliance
- Lets you test savings with two sliders: air-conditioner hours and dispenser hours off

## How the bill is modelled

```
Bill = kWh x (44.43 sen - incentive rate) + 1.6% KWTBB when use is above 300 kWh
```

The 44.43 sen is the sum of the TNB energy (27.03), capacity (4.55) and network (12.85) charges from 1 July 2025. The model matches nine actual bills (March to November 2026) to within RM0.03. It covers use up to 500 kWh a month.

## Example DAX

```
Simulated Bill RM =
VAR k = ROUND([Simulated kWh], 0)
RETURN CALCULATE(MAX(BillCurve[ModelBillRM]), BillCurve[UsageKWh] = k)
```

## Limitations

- Appliance figures are estimates based on wattage, daily hours and assumed running time. They were not measured.
- November and December 2026 are split by days from one meter reading of 828 kWh over 61 days.
- From August 2025 to February 2026, the model is RM0.30 to RM3.14 below the actual bill.
- The data covers one home, so the results do not represent all households.

## Tools

Power BI (data model, DAX, what-if parameters) and Excel (tariff model)

## Files

| File | Contents |
| --- | --- |
| `dashboard.png` | Dashboard image |
| `energy_data.xlsx` | Bills, appliances, tariff rates and modelled bills |

## Author

Wan Danish Rifdi, Bachelor of Economics (Energy), Universiti Tenaga Nasional

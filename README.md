# Ontario–US truck freight in Power BI

A four-page Power BI report on truck freight between Ontario and the United States in October 2026. It shows where the trade crosses the border, what it costs to move, which commodities carry it, and what happens to cost and volume under three what-if scenarios.

Open `ontario-us-truck-freight.pbix` in Power BI Desktop to use it.

## Pages

**Cross-border.** Trade value by border crossing, by US state and by commodity, split by direction. Total trade for the month was 22.27 billion USD, and Detroit handled 10.25 billion of it.

![Cross-border page](screenshots/cross-border.png)

**Freight cost.** Freight charges by crossing and direction, charges as a share of goods value, and the charge per kilogram. Freight charges came to 363.8 million USD, which is 1.63% of the value of the goods.

![Freight cost page](screenshots/freight-cost.png)

**Commodities.** Value, weight and freight charges for 15 commodity groups, with freight share and value per kilogram for each.

![Commodities page](screenshots/commodities.png)

**Scenarios.** Three sliders recalculate the page:

- Freight rate change, -20% to +30%: scenario charges and added cost for each crossing.
- Tariff, 0% to 25% of goods value: added cost by commodity and direction.
- Detroit diversion, 0% to 50%: moves that share of Detroit's trade to Port Huron and compares each crossing before and after.

![Scenarios page](screenshots/scenarios.png)

The scenarios are arithmetic on one month of data. They do not model how shippers or carriers would respond, so they are not forecasts.

## Data

The source is the TransBorder Freight Data published by the US Bureau of Transportation Statistics. The raw file for October 2026 (tables dot1 and dot2) was filtered to Canada, truck mode and the province of Ontario, then summed into the two files in `data/`:

- `Cross Border Truck Freight.csv`: 148 rows by direction, border crossing and US state.
- `Cross Border Commodities.csv`: 30 rows by direction and commodity group.

Values are in US dollars. Small crossings are grouped as "Other ports" and small states as "Other states". Shipment weight is reported only for freight entering the US, so the per-kilogram measures use that direction alone.

## Files

- `ontario-us-truck-freight.pbix`: the report.
- `data/`: the two CSV files the report loads.
- `theme.json`: the colour theme, applied in Power BI from Design > Import theme.
- `screenshots/`: the four page images shown above.

## Tools

Power BI Desktop, with DAX measures and what-if parameters. The raw data was filtered and summed before loading.

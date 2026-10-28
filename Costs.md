# Costs

The cost of a print is its filament plus its electricity.

```
cost = filament grams × price per gram of the spool
     + energy in kWh × price per kWh
```

## When a print ends

The recorder works out these numbers from the print's start and end:

1. **Energy.** The energy the printer used between start and end, read from Home Assistant. When that is not available, the average power times the duration.
2. **Average power** is the energy divided by the duration.
3. **Price per kWh.** The average price over the print's hours. If no price is known for those hours, the average of the last 27 hours.
4. **Filament.** The grams the print used, times the price per gram of the spool in use.

The result goes to InfluxDB and to the history. Assign a spool afterwards, or change a spool's price per gram, and the prints that used it are recalculated. **Restore cost** in the print detail works the costs of that print out again from Home Assistant's history.

## The predictor

The cost predictor on the dashboard, and in the print-ready step, works out the cost before the print:

- The filament comes from the file's metadata: the slicer's weight when it writes one, or the length of filament converted with a 1.75 mm diameter and the density of PLA (1.24 g/cm³).
- The time is the slicer's estimate.
- The price per gram is the chosen spool's, or the spool in use.
- The power is the average of the last 27 hours when that is above 5 W, otherwise 105 W.
- The price per kWh is the average of the last 27 hours.

It is an estimate: the real power and prices of the print's own hours decide the recorded cost.

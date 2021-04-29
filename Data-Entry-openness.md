A user can post a data value in Data Entry when all these conditions are met:

- Organisation Unit is open: `selectedPeriod.isBetween(orgUnit.openingDate, orgUnit.closedDate)`.
- Either there is no data input period (`dip`) defined for the selected period or, for that `dip`, this condition is met: `now.isBetween(dip.openingDate, dip.closingDate)`.
- Expiry days condition should be met: `dataSet.expiryDays == 0` or `periodSelected.endOf("month").add(dataSet.expiryDays, "days").isAfter(now)`
- Current date is within the Open Future periods: `Math.ceil(periodSelected.diff(now, "months", true)) < dataSet.openFuturePeriods` (change `"months"` to the dataset period type time unit).
- Data is not approved. Use the endpoint `/api/dataApprovals/categoryOptionCombos` to unapprove.
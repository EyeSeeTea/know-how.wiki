A user can post a data value in Data Entry when **all** these conditions are met:

- The Organisation Unit is open: `selectedPeriod.isBetween(orgUnit.openingDate, orgUnit.closedDate)`.
- Either there are no data input periods (dips) or, if some dip is set, the period then must exist and met this condition: `now.isBetween(dip.openingDate, dip.closingDate)`.
- Expiry days condition should be met: `dataSet.expiryDays == 0` or `periodSelected.endOf("month").add(dataSet.expiryDays, "days").isAfter(now)`
- Current date is within the Open Future periods: `Math.ceil(periodSelected.diff(now, "months", true)) < dataSet.openFuturePeriods` (change `"months"` to the dataset period type time unit).
- Data is not approved. Use the endpoint `/api/dataApprovals/categoryOptionCombos` to unapprove.
- On the POST payload, if no data set is passed, DHIS2 will get all the data sets used by a data element and apply the restriction from the union of data sets. In practice, that means that we should always send the data set ID.
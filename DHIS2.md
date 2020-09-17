## Install

[[Install a Dhis2 instance]]

## Monitoring

[[Monitoring a Dhis2 instance]]

## Version analysis

[[DHIS2 Version analysis]]

## Run and debug an stand-alone DHIS2 server

https://github.com/EyeSeeTea/ESTools/tree/feature/run-dhis2-war-with-debug/DHIS2/jetty_runner

## Using iframes with Dhis2 contents (development)

Including an iframe (Dashboard, Data Entry, ...) in an app just works when running it as an installed Dhis2 app, but in development, you'll face issues with the cross-domain access. Steps to solve it:

- Start a new Chrome process with the option `--disable-web-security`. A typical use case is to use also `--user-dir=~/.dhis2-dev` to keep it as a separate Chrome instance.

- Install the extension [Ignore X-Frame headers](https://chrome.google.com/webstore/detail/ignore-x-frame-headers/gleekbfjekiniecknbkamfmkohkpodhe).

## Data Entry openness

A user can post a data value in Data Entry when all these conditions are met:

- Organisation Unit is open: `selectedPeriod.isBetween(orgUnit.openingDate, orgUnit.closedDate)`.
- Either there is no data input period (`dip`) defined for the selected period or, for that `dip`, this condition is met: `now.isBetween(dip.openingDate, dip.closingDate)`.
- Expiry days condition should be met: `dataSet.expiryDays == 0` or `periodSelected.endOf("month").add(dataSet.expiryDays, "days").isAfter(now)`
- Current date is within the Open Future periods: `Math.ceil(periodSelected.diff(now, "months", true)) < dataSet.openFuturePeriods` (change `"months"` to the dataset period type time unit).
- Data is not approved. Use the endpoint `/api/dataApprovals/categoryOptionCombos` to unapprove.
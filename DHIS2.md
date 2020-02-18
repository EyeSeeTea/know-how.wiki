## Using iframes with Dhis2 contents (development)

A typical scenario is to include the Dhis2 dashboard or data-entry page in your app using a `<iframe />`. This just works when using an installed app, but in development you'll face issues with the cross-domain access. Proposed solution:

- Compile your own `dhis.war` with the `X-Frame-Options` disabled. Example for 2.32.3:

```
$ git clone https://github.com/dhis2/dhis2-core
$ cd dhis2-core/dhis-2
$ git checkout 2.32.3
$ vi dhis-web/dhis-web-commons/src/main/resources/META-INF/dhis/security.xml
$ # change <sec:frame-options ... /> for <sec:frame-options disabled="true" />
$ bash build.sh
$ cp ./dhis-web/dhis-web-portal/target/dhis.war /path/to/your/tomcat/webapps/ROOT.war
$ # Restart tomcat
```

- Re-start chrome with the option `--disable-web-security`. A typical use case is to use also `--user-dir=~/.dhis2-dev` to keep a separate Chrome instance for Dhis2 development.

## Data Entry openness

A user can post a data value in Data Entry when all these conditions are met:

- Organisation Unit: `selectedPeriod.isBetween(orgUnit.openingDate, orgUnit.closedDate)`.
- Data Input periods: Either there is no data input period (`dip`) defined for the selected period or, for that `dip`, `now.isBetween(dip.openingDate, dip.closingDate)`.
- Expiry days: `dataSet.expiryDays == 0` or `periodSelected.endOf("month").add(dataSet.expiryDays, "days").isAfter(now)`
- Open Future Periods: `Math.ceil(periodSelected.diff(now, "months", true)) < dataSet.openFuturePeriods` (change `"months"` to the PeriodType unit).
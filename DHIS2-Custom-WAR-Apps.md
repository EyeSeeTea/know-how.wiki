## WAR

* [SP/IP] [fix] When trying to delete a file (dataElement of type FILE_RESOURCE), the event PUT fails with a NullPointerException. https://github.com/EyeSeeTea/dhis2-core/pull/71

- [OCG] [fix] When syncing TEIs, copy only TEIs which have been updated: https://github.com/EyeSeeTea/dhis2-core/pull/70

## Apps

* Approval App:
    - [SP/IP] PoC Enable plugin mode so it can be used as an iframe with the standard infrastructure + custom props: https://github.com/EyeSeeTea/approval-app/pull/2
    - [SP/IP] Support lib build mode + filter option, used in data-management-app: https://github.com/EyeSeeTea/approval-app/pull/1

* Capture App:
    - [OCG] Fixes problem with "Save and add another" (origin: bug when there are validations on DEs on hidden sections) https://github.com/EyeSeeTea/capture-app/pull/1

* Tracker Capture App:
    - [SP/IP] Fix upstream bug when dataElement.valueType == "FILE_RESOURCE": https://github.com/EyeSeeTea/tracker-capture-app/pull/3
    - [OCG] Fix program rule warning error content (it showed empty): https://github.com/EyeSeeTea/tracker-capture-app/pull/1

* Event Reports App:
    - [OCG] Increase option sets selectors pageSize (default: 100, set to 500) + fix URL escaping, which fails whenever the option name has a non-alpha char (like &) -  https://github.com/EyeSeeTea/event-reports-app/pull/3

* Event Charts App
    - [OCG] fix URL escaping, which fails whenever the option name has a non-alpha char (like &): https://github.com/EyeSeeTea/event-charts-app/pull/2/

* Maps App:
    - [SP/OCC] Add new mode to show map and legend in the same page https://github.com/EyeSeeTea/maps-app/pull/1

* Data Visualizer App:
    - [OCG] Add + fix wrongly interpolated FR translations: https://github.com/EyeSeeTea/data-visualizer-app/pull/1
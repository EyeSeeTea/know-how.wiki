## Description

- Objective: Everyone brings to the meeting technical decisions/questions (DHIS2, React, TS, GNU/Linux,...) that impact all the teams in EST.

## Meeting (20/08/2023)

- [Eduardo] user-extended-app -> 500 on metadata users post -> Problem was that payload was missing `users[].userCredentials.id` (that was not required for DHIS < 2.37.9).

## Meeting (06/08/2023)

- Some features may be incremental.
- Coding dojo -> in addition to the training sessions, add more docs, discussion.
- Vite: create-react-app alternative, migrate skeleton-app -> new projects.
- Tools that can be useful in CI process (tests, increase of build zip, ...)
- Tests: at least complex logic entities.
- react/testing-library, mockito. mock data layer -> https://github.com/EyeSeeTea/uhcpw

- https://github.com/tokland/vite-react-playground
    - playwright (alternative to cypress) -> Incremental
    - type-route (alternative to react-router-dom)
    - zustand (global state manager) -> Incremental
    - Custom Lodash (Collection, HashMap, ...) -> Incremental
    - CancelableAsync -> Future (called Async). map, flatMap, sequential
    - ...

## Meeting (08/06/2023)

- Bundle size:

    - Analyze current bundle size:
        - yarn add -D source-map-explorer
        - GENERATE_SOURCEMAP=true yarn build
        - Add script to package.json: "analyze": "source-map-explorer 'build/static/js/*.js'",
        - yarn analyze

    - Github action for diff size: https://github.com/marketplace/actions/bundle-size-diff

- Sneha:
    - Glass: Top-down/bottom-up approach for Glass
    - Glass: program rules engine. How to test? Separate to NPM package?

## Technical decisions (12/03/2023)

- Eduardo: DHIS2 (2.38) GET /api/events?filter=...&order=... -> SQL bug

- Sneha: POST dataValueSets

- d2-docker:
    - DHIS2 >= 41 need Java 17 (PR in d2-docker, required for create core)
    - export debug PORT-1000 -> Idea
    - https://github.com/EyeSeeTea/know-how/wiki/Debug-DHIS2-Instance

- feedback-app (jquery, github/clickup) -> feedback-component (react, clickup)

## Technical decisions (26/03/2024)

- Sneha: async tracker (to be reviewed in more detail)
- Eduardo: data entry instantaneous indicators? data-entry does with `eval`. Probably best option: analytics (continuous). Also: categoryOptionCombo.displayName not translated from categoryOption.displayName
- Arnau: 1) `d2-docker start --debug-port=N` tested by Sneha/Ana, 2) "audit" SQL table may come handy: `select createdat, audittype, auditscope, createdby, klass from audit where auditscope = 'TRACKER' order by createdat desc limit 20`

## Technical decisions (09/04/2024)

- Eduardo: d2-ui-components, errores typescript con yarn link en un proyecto con vite (nuevo skeleton).
- Jorge: añadir al wiki know-how casos de uso clean arch con escenarios típicos en EST apps React.
- Arnau: latest DHIS2, plugin js deprecated, how to render visualizations in our React apps (uses iframe) -> Jorge

- Milorad: meet for initial handover, still a lot to go (CNB, Samaritans, OCG, MSF, ...)
- Arnau: how to use Oslo apps: approval-app, capture-app, something else? dashboard-app, ...
 -> preguntas para Oslo

## Technical decisions (23/04/2024)

- Ana: 
  - Question about api `~rename` function, is it supported in d2-api? YES
   `displayShortName: { $fn: { name: "rename", to: "shortName" } } as const`
   https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/metadata.html

- Eduardo: 

  - `dataElement.valueType = "REFERENCE"`. Can we use that to reference to event (by ID). We don't know. Check if an update trigger some validation in the backend. Check dhis2-core.
  - How to reduce events response -> use filters (by TEA and Data elements -> Sneha does this in glass)

- Sneha: 

   - A condition about a programRule override should be in data or domain? as rules are a concept of the domain, we want this condition in the domain (use case or entity)

https://drive.google.com/file/d/1qU-LADqfYkJZpSqjdrz5Zmv22o6l60gK/view?usp=drive_link

## Technical decisions (07/05/2024)

- Sneha: browser cache. Which layer in clean arch?

- Jorge: git flow branches names? some mismatch feat vs feature -> let's create a page in the know how with the decisions.

- Eduardo: Data Entry app bug on double click data value -> history/audit pop-up (already reported by Ina in JIRA).

- Arnau: Typescript: Instead of using `[a, b, c].join(", ")`, create a utils function `function join(strings: string[], joinChar: string): string` and use `join([a, b, c], ", ")`. This makes sure only string values are to be joined (useful on refactors). In general, write your TS code so the compiler can help you.

https://drive.google.com/file/d/1xtUs_JlCBjrw97U5DiLUDaBi1qOInhGv/view?usp=sharing&ts=663a1e24

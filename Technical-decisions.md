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

## Meeting 04/06/2024

- Ana: discussion about skeleton for libraries. We will try to re-use and expand [dhis2-script-skeleton](https://github.com/EyeSeeTea/dhis2-script-skeleton), because the base it's very similar (we'll create a separate build script for the library)

- Eduardo: translations in user-extended-app not working. Problem: defaultNs overriden by feedback-component. Quick/hack solution: set defaultNS to app. Solution for the long run: i18n.t abstracted in src/utils/i18n.ts, pass explict ns (namespace) and use it in all our application. Check also https://github.com/EyeSeeTea/central-planning-reporting/blob/development/src/utils/i18n.ts (typed interpolation)

- Sneha: do you have templates / guidelines to write technical documentation? Example for OCC: https://docs.google.com/document/d/1WNvGY5RDxyVrog4-GgwABA_I4dvh-8F4wJYu2Sk-V8E/edit example for: https://docs.google.com/document/d/1UPxwHFBj8sVCBgPaqztwOVGb9wpt_rmWr-9R5cMUu2s/edit - To check: https://app.diagrams.net/, https://sequencediagram.org/ -> Add notes to PR template.

- Jorge: Created https://github.com/EyeSeeTea/know-how/wiki/Clean-Architecture-Examples-%E2%80%90--Import-from-File Check and ask him in case of doubts / something to expand on.

## Technical decisions (18/06/2024)

- Ana: Question about DHIS2 API response extranet.who.int/dhis2-dev -> http_code=333. Nacho: It's the WHO firewall. Sometimes it fails  even with url.length 2K.

- Nacho: metadata-sync, which changes we'd like in the backend? events async/sync problem, OU tree performance, step when selecting OUgroups. Anything more? 
   - Eduardo: /api/metadata?defaults=EXCLUDE (https://dhis2.atlassian.net/browse/DHIS2-17564)
   - Jorge: 
    // Due to a limitation in the analytics endpoint, it's not possible request with dx dimension by program stage and data element
    // only program and data element is allowed. For this reason the complex id for program data element to aggregated data element is
    // program-dataElement
    // Jira-issue: https://jira.dhis2.org/browse/DHIS2-12382

- Eduardo: if dataValues.count = 0 -> analytics not created, we get an error about "analytics" table not being created.

- Arnau: Snyk, Dependency-Track, used in mdSync.

## Meeting 02/07/2024

Ana
* What is best way for custom debounce implementation - Jorge will share implementation
* Should we use type/interface for Props of React Component - use type by deafult, and use interface only if required as per coding dojo
* vitest version is very old in skeleton app 0.32.2, can we update the latest version ? -  yes, lets update. 


Eduardo 
* Nothing to call out.

Jorge
* New feature of metadata sync, for syncing data in the background when it takes too long - Need more context on requirement. Something similar done in AMR surveys, code to be shared.

Sneha
* How to pass credentials as parameter to script? - Do not use source .env (wont work on windows), use a json file instead OR probably better just to use env infrastructure: https://www.npmjs.com/package/dotenv 

Arnau 
* Remember to match version of node in .../.github/workflows/main.yml with version in .nvmrc

## Meeting 16/07/2024

Sneha

- [Zebra] hardcoded IDs in data layer? better try to use maps by code.
- [Zebra] trackedEntity.code?: d2-api missing

Eduardo
- [CPR] How to filter TEIs by empty attribute: `filter=TEAID:eq:` does not work. `TEAID:eq://` does not work either (valid?)

Ana
- [Glass] Loops with many requests: try to reduce requests by asking for all groups (of orgUnit or periods...). It always depends on the features of a particular DHIS2 endpoint.

Arnau

- https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-master/data.html -> dataValueSets >= 2.39 has now filter by dataElement (multiple values)

## Meeting 30/07/2024

Ana

- [bulk load / glass] Eduardo developed a selector for dataElements of type ORGANISATION_UNIT (only aggregated). Ana has done the same with program data elements (with a special requirement: selectable org units are not the same than the main org units selector). Do we want this to integrate it in upstream Bulk Load.

Arnau

- As discussed with Sneha (https://github.com/EyeSeeTea/d2-api/pull/149), we should have different
types for GET and POST operations (objects to be POSTed are always smaller). That's typically also true for repository level: `getPost(): Post` vs `savePost(post: PostToSave)`.

Sneha

- Discuss about metadatasync vs custom sync script (in the app). Typically, we'll use the latter if we have simple/custom requirements.

- Status of DHIS2 rule engine. Maybe Jorge knows about it?

## Meeting 13/08/2024

Eduardo:

- New feature dataStore API - http://localhost:8080/api/dataStore/d2-autogen-forms?fields=.&page=2&pageSize=10&totalPages=true -> How to integrate in d2-api? Let's add a new method: `getItems(): Response<Record<string, unknown>>`

Arnau:

- Fully typed `i18n.t`: https://github.com/EyeSeeTea/dhis2-app-skeleton/pull/91/files

Ana:

- Zebra. d2-api: let's add user.username (currently only in user.userCrendentials). <= 2.40 has username at root and userCredentials. In 2.41 we see that userCredentials has disappeared and fields have been moved to the root (some seem to be missing? lastLogin, ...)

## Meeting 27/08/2024

Ana:

- Discussion about customizing maps-app (iframe? dhis2 pluginWrapper infrastructure?)

Arnau

- Discussion about the usage of const strings for values (example: status -> "enable", "disable") vs enum. Let's try enum's.

Eduardo:

- Discussion about training-app being used as a React component (with npjs package). Add a new build mode: component.

Florian:

- Endpoint /analytics/enrollments/query, not implemented in d2-api. Policy? Let's implement it. Eduardo already did it in CPR app.

Sneha:

- Discussion about clean architecture in Zebra (useCase merging info from many repositories)

## Meeting 10/09/2024

Ana: 

- Custom maps-app. How to have both the core and the custom installed in an instance? core_app=true/false. It's ok to have both at the same time. Let's keep different base branches in Github (independent branches): https://github.com/EyeSeeTea/dhis2-android-capture-app/branches

Sneha: 

- metadata-sync: scheduler to reload rules (in case of update).

Arnau: 

- Typescript: we reviewed down-casting (unsafe, needs type-guards / Codec) vs up-casting (100% safe).

## Meeting 24/09/2024

Eduardo:

- Endpoint metadata, defaults=EXCLUDE|INCLUDE, JIRA issue, DHIS2 team had forgotten about it.

Sneha:

- Tracker post events with dataValues, async=true fails, async=false works. It appears when the dataElement type was changed but the current value does not match new type. -> JIRA issue will be opened

Arnau:

- d2-api new tracker refactors, let's try the branch in our applications: https://github.com/EyeSeeTea/d2-api/pull/151

## Meeting 08/10/2024

Jorge: Clean Arch clarification - https://github.com/EyeSeeTea/know-how/wiki/Clean-Architecture-Examples-%E2%80%90-Export-to-file

Arnau: Typescript 5.6 stable. Improved checking of truthy predicates.

## Meeting 22/10/2024

- Ana: The code for custom charts that Jorge did for WHO-Barcelona: does it make sense to create a generic library so it can be used in other projects? (something similar will be needed in Zebra).

- Eduardo: question about unknown ID in the error response (Not metadata. Maybe event? Finally: enrollment, table programinstance)

- Arnau: Let's make https://github.com/EyeSeeTea/dhis2-app-skeleton a collaborative effort, all DEVs can open PRs so improvements in apps get to future projects. Then we discussed some of these things: having a unique `repositories` object; or how to have a good `displayName` for React components in the React Dev Rools. Proposal: https://github.com/EyeSeeTea/dataset-configuration/pull/468#discussion_r1810399248

## Meeting 05/11/2024

- Sneha: how to know the date of the latest analytics run? problem: it's in local timezone (so we need: serverDate + timeZone -> UTC)

- Eduardo: [d2-api PR](https://github.com/EyeSeeTea/d2-api/pull/152), endpoint dataValues -> added new param `dataElement: [ID1, ID2, ...]`

- Ana: how to save small & scientific numbers in event dataValues? two options: 1) as string, if no calculations from DHIS2 are needed 2) Change the unit so the very small values are bigger (example: 1e-9 -> assume units μ 1-e6 -> 0.001)

- Arnau: We have React typed routers in Zebra and new DataSet Configuration apps, we can learn from these experiences for 100% type-safe routes: https://github.com/EyeSeeTea/dataset-configuration/blob/0ca0c93ac43c549c00c07f71912cf272196319ca/src/webapp/routes.ts, https://github.com/EyeSeeTea/zebra-dev/blob/development/src/webapp/hooks/useRoutes.ts

## Meeting 19/11/2024

- Ana: question about clean architecture, import a file (in addition of event post) -> new repository. CaseFileRepository.

- Eduardo: getList -> different entity, different repo? yes. Rule of thumb: the methods on a given repository should use the same entity.

- Jorge: Pair-programming proposal to check complex PRs in depth (part of the Coding Dojo?). To discuss. Consultancy hours.

- Sneha: how to return warnings/errors? create a custom type (ex: {metrics: Metric[], warnings: string[]}). But this kind of types should be return from domain (ie use cases) and not repositories. Now we can easily test the logic.

## Meeting 03/12/2024

- Eduardo: question: "what's the official way to use visualizer plugin as the old plugins have been removed?". That's something we did in CPR, we login the plugin.html and pass props. However, we note that DHIS2 has no documentation nor the code is typed, so we need inspection of code or network tab. 

  - https://docs.dhis2.org/archive/en/2.30/developer/html/webapi_plugins.html

  - https://play.im.dhis2.org/stable-2-40-6/dhis-web-dashboard/#/
    - https://play.im.dhis2.org/stable-2-40-6/dhis-web-maps/plugin.html
    - https://play.im.dhis2.org/stable-2-40-6/dhis-web-data-visualizer/plugin.html
    - https://play.im.dhis2.org/stable-2-40-6/api/40/visualizations/DeRrc1gTMjn?fields=id,displayName~rename(name),type...

## Meeting 17/12/2024

- Ana: 1) import data in ZEBRA. 2) Symmetric crypto: https://www.npmjs.com/package/cryptr (but other libraries will do as well), 3) links in short.io, redirects in browser, how? Limitations of browser (to check), can get the URL of a 302? (probably no). If necessary, build a custom service that returns the redirect URL in the client.

- Eduardo: [d2-ui-components, OrgUnitSelector] Does it make sense to add a new argument to the onChange prop? yes, let's add it without breaking existing code.

- Jorge: 2.41 adds a new auth endpoint with support for 2FA: https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/users.html?h=develop+2.41#webapi_user_login

## Meeting 14/01/2025

- Sneha: 1) she has prepared a visual class diagram with clean arch for zebra. 2) zebra dhis2 update 2.38 -> 2.41, how to test? only integration test can catch this (we typically only have units) 3) dataStore big value size, what to do? maybe segmentation acrosss different keys? also, check the latest DHIS2 changes (pagination) to see if something is relevant. Check also https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/data-store.html#partial-update-experimental

- Eduardo: d2-api new tracker instances object in 2.41 is now trackedEntities/events/enrollments (transparently)

## Meeting 28/01/2025

- Arnau: 
  - Eslint rule to force usage of string in literal templates: ``this must be a string: ${name}``: https://typescript-eslint.io/rules/restrict-template-expressions/

- Ana: 
   - Glass 2.41: d2-api, when to update? proposal: some time before a (medium/major) release so it can be tested together with the new features.
   - Glass 2.41: d2-api, fields in new tracker that are not optional -> PR https://github.com/EyeSeeTea/d2-api/pull/158
   - Futures: sequentialWithAccumulator -> useful to get values even if there was an error. Test and add to dhis2-app-skeleton if ok? -> YES.

- Eduardo:
   - data-quality-app: Problem with POST new tracker validationResult.getErrors() -> review authorities, review core code.

- Jorge:
  - training-app in capture plugins -> only shown inside the iframe, cannot use all the viewport.

## Meeting 11/02/2025

- Sneha:
   - [Zebra] we need to store the mapping between an "Disease Event Tracker" and associated indicators. This list will keep growing with time. Instead of using data store, we are thinking about create a event program. What is the opinion on using programs to store configuration / "data about data"? who creates the data? the application.

https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/data-store.html

Both options are OK (now data store has fields+pagination). 

When to use events? if you expect to use visualization features and filtering out of the box. 

When to use data store? full flexibility with the JSON types, or cannot modeled with events. You don't need any extra metadata to be setup in the instance.

- Ana:
   - [Zebra] We have to create a TEI in a ZEBRA tracker program and mapping this TEI to another TEIs from another tracker programs which have events with number of cases: for this they have one attribute to add the ZEBRA TEI id.
Then we have a screen in the app with visualizations of the ZEBRA TEI created, and these visualizations show the number of cases (that is an information inside the TEIs of the other program). So we have to create the correct program indicator → for this we have thought that once we do the link between ZEBRA TEI and the others,  we can create the program indicator with a filter using the ZEBRA ID attribute == “ZEBRA TEI id” -> check TEI relationships, check with the metadata team.

   - [skeleton] Future.sequentialWithAccumulation in skeleton

## Meeting 25/02/2025

### Arnau

- d2-api v40: https://github.com/EyeSeeTea/d2-api/pull/161

---

DHIS2 Developer Meeting (30/01/2025): The New Data Store Management App

[Watch on YouTube](https://www.youtube.com/watch?v=skgoQg-kPos)

## Current Data Store App (8 Years Old)
- [App v41 in Play](https://play.im.dhis2.org/dev-2-41/dhis-web-datastore/index.html)
- Only supports **global dataStore**
- Deprecated UI, **not intuitive UX**

## New Data Store App
- **Demo:** [Preview](https://pr-139.datastore.netlify.dhis2.org/#/dataStore) *(Final decision: 2-page layout)*
- **Code:** [GitHub Repository](https://github.com/dhis2/datastore-app/tree/beta)
- **New Features:**
  - Supports **user dataStore**
  - **Updated UI/UX**
  - Support for **sharing settings** *(TODO, coming soon)*
  - Support for **downloading namespaces** *(TODO)*
  - **New codebase**: `app-platform v2` with `Vite + TypeScript`
  - **Tree view removed**
  - **Code view** using `react-codemirror`
  - Expected **public release with v42`

## CodeMirror vs Monaco Comparison

| Feature           | CodeMirror | Monaco |
|------------------|-----------|--------|
| **Size**         | 500k      | 5M     |
| **Mobile Support** | ✅       | ❌     |
| **API Simplicity** | ✅       | ❌     |
| **Offline Mode** | ✅       | ❌     |

### Dumebi

https://github.com/EyeSeeTea/amr-surveys/pull/84/files

- amr-surveys: PWA mode with vite plugin. For now, app support, no POST values.
- Wiki: offline mode
- To make a PR against for skeleton App

### Jorge

  - Deprecated github actions provoke bug -> Error: This request has been automatically failed because it uses a deprecated version of `actions/cache: v2`. Please update your workflow to use v3/v4 of actions/cache to avoid interruptions. Learn more: https://github.blog/changelog/2024-12-05-notice-of-upcoming-releases-and-breaking-changes-for-github-actions/#actions-cache-v1-v2-and-actions-toolkit-cache-package-closing-down

  - PR fixing the bug in metadata sync https://github.com/EyeSeeTea/metadata-synchronization/pull/987


### Ana

- Refactor Scheduler in Metadata Sync following Clean Architecture -> Scheduler is more similar to a View and we need to decouple the logic 


## Meeting 11/03/2025

### Jorge

I see limitations in the struct approach to create domain entities.
* It’s not friendly overwrite create method with validations to avoid to have default create without validations

```TypeScript
export type EmailProps = {
    recipients: string[];
    subject: string;
    text: string;
};

export class Email extends Struct<EmailProps>() {
    /* TypeScript error
      Class static side 'typeof Email' incorrectly extends base class static side '{ create: <U extends Struct<EmailProps>.Base>(this: new (attrs: EmailProps) => U, attrs: EmailProps) => U; }'.
  The types returned by 'create(...)' are incompatible between these types.
    Type 'Email' is not assignable to type 'U'.
      'U' could be instantiated with an arbitrary type which could be unrelated to 'Email'.


     static create(props: EmailProps): Email {
        // Validation logic here
        
        return new Email(props);
    }
    */

   // It's necessary so
    static create<U>(this: new (props: EmailProps) => U, props: EmailProps): U {

        return new this(props);

    }
}
```
* It's not valid for value Objects because has implicitly _update that it should no exist in value objects

* If you compose value object or entities with other value objects is normal to have different input data and input props to create value objects in the entity to centralize errors and this is not possible using struct: Example: 

Email Address valueo object
```TypeScript
export interface EmailAddressProps {
    value: string;
}

const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

export class EmailAddress extends ValueObject<EmailAddressProps> {
    public readonly value: string;

    private constructor(props: EmailAddressProps) {
        super(props);

        this.value = props.value;
    }

    public static create(email: string): Either<ValidationError, EmailAddress> {
        const error = this.validate(email);

        if (error) {
            return Either.error(error);
        } else {
            return Either.success(new EmailAddress({ value: this.format(email) }));
        }
    }

    private static validate(email: string): ValidationError | undefined {
        const isValid = EMAIL_PATTERN.test(email);

        return isValid
            ? undefined
            : { property: "value", error: "invalid_email", description: "Email must be a valid email address" };
    }

    private static format(email: string): string {
        return email.trim().toLowerCase();
    }
}

```

Email entity
```TypeScript
export type EmailData = {
    recipients: string[];
    subject: string;
    text: string;
};

export type EmailProps = Pick<EmailData, "subject" | "text"> & {
    recipients: EmailAddress[];
};

export class Email extends ValueObject<EmailProps> {
    public readonly recipients: EmailAddress[];
    public readonly subject: string;
    public readonly text: string;

    private constructor(props: EmailProps) {
        super(props);

        this.recipients = props.recipients;
        this.subject = props.subject;
        this.text = props.text;
    }

    public static create(data: EmailData): Either<ValidationError[], Email> {
        const recipientsError = data.recipients.length === 0;

        if (recipientsError)
            return Either.error([
                {
                    property: "recipients",
                    error: "invalid_recipients",
                    description: "Email must have at least one recipient",
                },
            ]);

        const emailResponses = data.recipients.map(email => EmailAddress.create(email));

        const emailErrors = _.compact(
            emailResponses.filter(response => response.isError).map(response => response.value.error)
        );

        if (emailErrors.length > 0) {
            return Either.error(emailErrors);
        } else {
            const emails = _.compact(emailResponses.map(response => response.value.data));

            return Either.success(new Email({ ...data, recipients: emails }));
        }
    }
}

```

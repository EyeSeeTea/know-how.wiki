## Meeting 2025/10/21

### Eduardo

Error when creating d2-docker core v41:

```shell
d2-docker create core docker.eyeseetea.com/eyeseetea/dhis2-core:41.6 --war=dhis2-stable-41.6.0.war
```

```shell
 => [internal] load build definition from Dockerfile                                                               0.1s
 ...
 => ERROR [ 6/11] RUN keytool -importcert -alias who_mail_ichigoout -file /DHIS2_home/who_pub_cert.cert -keystore  1.5s
------

keytool error: java.lang.Exception: Input not an X.509 certificate
```

I think this is related to the content of the [certificate here](https://github.com/EyeSeeTea/d2-docker/blob/master/src/d2_docker/images/dhis2-core/java-17/who_pub_cert.cert) since it only contains a relative path.

```
../who_pub_cert.cert
```

This works correctly for v42 because the certificate in that version includes a valid X.509 block: [certificate for this version](https://github.com/EyeSeeTea/d2-docker/blob/master/src/d2_docker/images/dhis2-core/java-17-tomcat-10/who_pub_cert.cert)

```
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

### Carlos

Minor bugs in d2-docker:

- starting with `d2-docker start -k`, it will still reset the apps, dataValues and documents to the ones present in the image. It only overwrites the content from the image to the container, no deletions are made. Since DHIS2 does not allow to edit files, dataValues and documents will still be the same, but for apps, it may restore a previous version. Created a PR with a fix, but just to let you know that any restart might restore a previous version unless you create a commit.
- `d2-docker rm` will not remove the images if you have started them at some point, complaining that a container is referencing them. It is a consequence of the update from `docker-compose (v1)` to `docker compose (v2)` since the behavior of a `docker compose ps` does not show any stopped container, but `docker-compose ps` does. Created a PR with a fix.
- `core` container might not finish starting if there is any machine named `data` in the same network. Having a search domain in the DNS configuration of the host machine is the main concern, since a DNS request for just `data` won't probably get attended (it would be different if such a `data` entry were in the `/etc/hosts` of the host machine, though), but it might get a response for a FQDN such as `data.domain.com`. PR created to remove search domains inside the `core` container. Note that this "fix" might have side consequences in certain conditions: since we have removed the search domain from the tomcat process, any route, proxy, e-mail server, sms server, etc configured in DHIS2 will need to have a FQDN instead of a short name. I.e. if you had configured a SMTP server as "mail:587", it will require "mail.domain.com:587" from this point forwards.

Created a new backup script for files (dataValues, documents, apps, etc) for tomcat instances: instead of a whole tar.gz with all files, it creates a folder for each day, having hard links for previous backups, minimizing disk usage (a typical day would only add less than 20MB, sometimes as little as 1MB). The script does check size and modification date from the actual data and the previous backup, so any update to an app would be backed up as well. It also compresses any file that benefits from at least a 5% size reduction. Deletions of any old backup can be done without worries, since if the contents are referenced from later backups, the data won't be deleted. This allows for having "snapshots" of each day for a very long time (365 days) with the least disk cost possible (around the size of the original folder, depending on the actual content of the dataValues), but has the disadvantage of having a single copy of the backed up files. 

### Geonina
1. Allowing scripts in new data-entry app
    - remove script removal and manually run scripts
    - add legacy bridge
    - new events to replace field change
    - triggering change
    - changes to add compatibility in other apps may not be trivial
2. PR review guide for Juniors https://github.com/EyeSeeTea/know-how/wiki/PR-Guide

### Ana & Matias

- Core bug with async import jobs (TRACKER_IMPORT_JOB) happened in production. Continuation of previous investigation.
  - One single job of the same type can execute at a time system-wide.
  - If one job is taking more time than `jobsRescheduleAfterMinutes` (system settings -> Scheduled jobs -> number of minutes.. stale job..), the housekeeping job marks it as FAILED in the db. However, the job worker continues running.
  - This causes an internal queue of jobs to contain the same job ids multiple times. Job details and statuses are only stored in-memory. API responses are inconsistent, no clear way to check which worker is running.
  - using d2-api `api.system.waitFor("TRACKER_IMPORT_JOB", id)` will poll for job status until a response is returned (even an empty string). This can take as long as the expensive job finishes. Consider using `maxRetries` param.

### Matias

- When adding d2-api to a capture-plugin project, it makes the build fail because two react versions are in conflict. To workaround it, added --no-verify to `d2-app-scripts build --no-verify`. 
  - Should we consider removing the react dependency from d2-api? creating separate package vs moving to optional peerDependency.

## Meeting 2025/10/07

### Arnau

**Use case:** Update an event when some of the data elements of the program stage have been removed. We get 409 `"DataElement 'yAxNDLaQMJv' is not part of 't4q1pnIvnHw' program stage"`.

**Solution:** New tracker has POST `/api/tracker?validationMode=FULL|FAIL_FAST|SKIP` -> use "SKIP"

https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-239/new-tracker.html

(aggregated data values has POST `/api/dataValueSets?force=true`)

Apparently, we have not used it yet in any project:

https://github.com/search?q=org%3AEyeSeeTea+validationMode+language%3ATypeScript&type=code&l=TypeScript

### Eduardo

Disabled property for columns in Table component: https://github.com/EyeSeeTea/d2-ui-components/pull/251

### Ana
Uploading a file of 500MB in client-side:
- Workflow: User uploads a file in the browser > Client-side validation using all rows > Upload file to DHIS2 Reports → Resources if all ok and set this file to be async uploaded as TEIs/Events/DataValues at night using a script > in this script: downloads the file from Reports → Resources, read all, run custom validations and program rules, if all ok upload to dhis2 in chunks

- We need to upload an read a file (CSV, TXT, XLSX) to validate the data before uploading both the file and the data to dhis2
- When we read the file to validate it, the entire file is loaded into the browser’s JavaScript heap (Chrome ~2GB and Firefix 2-4GB) and we have an out of memory
- I have created [a proof of concept to read in chunks the file](https://github.com/EyeSeeTea/glass-dev/pull/360), this test proves that for big CSV and TXT files we can parse files safely in the browser, but we had 3 million rows so with bigger files we will have same OOM problem again:

<img width="777" height="390" alt="image" src="https://github.com/user-attachments/assets/c0091d6b-0620-4f06-81bf-4d5db0a2f7cf" />

- We need a solution for being able to manage all this data and also another problem we can have is with big XLSX files, we cannot use the "read in chunks" approach. For example for manage the data: if we need all the data in the browser we can persist it into a client-side storage layer like IndexedDB(built-in browser database for storing structured data). This way the full dataset lives on the client side, so we can query it in pages without exceeding memory limits.

Summary:
1. For files (CSV, TXT, XLSX) that are not very large, the same code we have now
2. For big CSV/TXT files: we can read in chunks + some solution to persist data in client-side without OOM (all client-side)
3. For big XLSX files: we need to load the entire file so we need to find another solution to manage the memory limits (maybe some server-side solution?)
4. Or all the big files procesed in the server-side

### Matias

- Instructions, custom modes, prompts for copilot: Create a new repo or reuse existing repo?
- MDSync instances selector perf optimization: avoid re-fetching instances list. Using Context vs. Caching at repo level vs. other alternatives. 
- https://github.com/EyeSeeTea/widp-know-how/wiki/DHIS2-Core-Fork

### Geonina
- containerized script for portable execution: https://github.com/EyeSeeTea/clickup-time-control/tree/feat/clickup-to-dhis2
- running in n8n: npm > docker

## Meeting 2025/09/23

### Jorge

New error Routes endpoint.

Sending a POST using form data with a binary file doesn't work

https://dhis2.atlassian.net/browse/DHIS2-20130

### Geonina
1. **2.42 update in GET `/api/metadata`**
- seems like `identifiable` is only used for token operator now https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-242/metadata.html
- looks like it's treating it as a property causing an error 
    - ERROR: https://play.im.dhis2.org/stable-2-42-1/api/metadata?attributes:fields=id,code,name&attributes:filter=identifiable:in:[IRID]
    - using `token` operator works https://play.im.dhis2.org/stable-2-42-1/api/metadata?attributes:fields=id,code,name&attributes:filter=identifiable:token:IRID

- works in 2.41 https://play.im.dhis2.org/stable-2-41-5-1/api/metadata?attributes:fields=id,code,name&attributes:filter=identifiable:in:[IRID]

- can't use rootJunctions , so to fix compatibility, we need to split `identifiable:in` queries. 
    - Two (code + id) larger requests + merge
    - multiple (9) smaller metadata specific requests 

2. **Bulk-load -** [dynamic tei validation](https://github.com/EyeSeeTea/Bulk-Load/pull/368/files#diff-89bab468fa92d89bd645580a67a0f912679cafd0e2ff66648b3c7f968de4deb4)
What are potential issues of making this dynamic?
```
// Excel shows all empty rows, limit the maximum number of TEIs
const maxTeiRows = 1024;
```
3. Simulate iPhone

### Ana & Matías

- [Updates from last meeting](https://github.com/EyeSeeTea/know-how/wiki/Technical-decisions#ana--mat%C3%ADas-1)

- Empty `[]` responses from `GET /system/tasks/TRACKER_IMPORT_JOB/id` and `GET /system/tasks/DATAVALUE_IMPORT/id` while importing/deleting. For a while, the responses are empty, but then the information starts to appear and it takes a long time for a few items. Importing/deleting takes a very long time because of this. (tested in dev.eyeseetea). In pre prod, we had the same problem but it never returned the information until the instance was restored over the weekend.

[Screencast from 2025-09-19 15-36-57.webm](https://github.com/user-attachments/assets/901cee45-e9c7-40eb-931d-a2e786f0234c)

### Arnau

DHIS2 Developer Meetups 2025-09-11

Summary: Vite app platform now allows extensible configs, enabling aliases, plugins, globals, and monorepo support with real-world usage in Capture, Growth Charts, and Event Visualizer. The DHIS2 CLI alpha reduces size, drops Yarn 1 lock-in, supports pnpm/npm, simplifies bootstrapping, and plans richer templates, documentation, and further optimization.

https://app.clickup.com/t/869ah841u?comment=90120156039306

### Matias

- To consider creating a `capture-plugin` skeleton

### Carlos

- `HomePage App` does not work on v2.42

- As already mentioned, on v2.42, the user attribute for 2FA, `twoFactorEnabled`, is missing from both schema and API. All previous attributes were removed consciously (`twoFA`, `userCredentials`), but this has to be a mistake since there is no documentation regarding its removal. It affects `Users App`, `User Extended App` and some scripts from WIDP that use the value to enforce 2FA compliance. Opened a [jira](https://dhis2.atlassian.net/browse/DHIS2-20097) issue.

- Migrating from our custom v.2.41.5-eyeseetea-fork3 to v2.42 or later may cause some issues during flyway migration, since our custom version back-ported a couple migrations and all of those that should have run prior to them cause the process to fail. You may skip this behavior and run all pending migrations regardless of the order (taking into account that the only pending migrations were for v2.42) by adding `flyway.migrate_out_of_order = on` to the `dhis.conf` file of the instance.


## Meeting 2025/09/09

### Jorge

I've found an error in 2.41.4 in new tracker endpoint.

The error is when you send a post with attributes to delete (with empty or null value) under tracked entity and enrollment.

Dhis2 mark twice the same attribute to delete and hibernate throws an exception unmanaged by dhis2.

```json
{
    "trackedEntities": [
        {
            "enrollments": [
                {
                    "attributes": [...],
                    "events": [...]
                }
            ],
            "attributes": [...],
            "relationships": [...]
        }
    ]
}
```

The final response error is:

```json
{
    "httpStatus": "Internal Server Error",
    "httpStatusCode": 500,
    "status": "ERROR",
    "message": "Cannot invoke \"org.hisp.dhis.tracker.imports.report.PersistenceReport.getStats()\" because \"persistenceReport\" is null"
}
```

In 2.41.4 the solution is send attributes only under tracked entity but the solution provokes errors in 2.40 to create new attributes.

In 2.40 is necessary send the attributes under enrollment 

In Metadata Sync, Matias added a change to use transformations to create the payload according to the version. 

Important: Internally, attributes belong to the Tracked Entity, and there’s an ongoing task to remove attributes from Enrollment to avoid confusion/errors ([Tracked entity attributes under TrackedEntity, not Enrollment](https://dhis2.atlassian.net/browse/DHIS2-16093)).

### Ana & Matías

- d2-logger using event program logger: Error found in v2.41.5 using new tracker endpoint importing events to an event program asynchronously (ticket https://dhis2.atlassian.net/browse/DHIS2-20098)

```
db-1       | 2025-09-08 16:45:26.991 CEST [179] ERROR:  duplicate key value violates unique constraint "uk_rqkhk3ebvk1kflf7qigbaxeyp"
db-1       | 2025-09-08 16:45:26.991 CEST [179] DETAIL:  Key (name)=(TRACKER_IMPORT_JOB (1757342726927)) already exists.
db-1       | 2025-09-08 16:45:26.991 CEST [179] STATEMENT:  insert into jobconfiguration (uid, code, created, lastUpdated, lastupdatedby, name, queuename, queueposition, cronExpression, delay, jobtype, schedulingtype, jobstatus, lastexecutedstatus, executedby, enabled, jsonbjobparameters, jobconfigurationid) values ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18)
```

We don't use await in the logger because we don't want to stop the script execution to wait for each log. 

Key name duplicated because they use timestamp to build unique name for the job (Found by Matías) https://github.com/dhis2/dhis2-core/blob/master/dhis-2/dhis-api/src/main/java/org/hisp/dhis/scheduling/JobConfiguration.java#L208

WORKAROUND (not tested): don't use timestamp as key --> https://github.com/EyeSeeTea/dhis2-core/pull/99

- Random error found in v2.41.5 using the method upload from Files in d2-api: 1st POST to fileResources and then POST to metadata with new document in documents array (ticket https://dhis2.atlassian.net/browse/DHIS2-20096). Maybe related to https://community.dhis2.org/t/metadata-import-in-version-2-41/60333 (PR with fix https://github.com/dhis2/dhis2-core/pull/17846)

```
{
    "httpStatus": "Internal Server Error",
    "httpStatusCode": 500,
    "status": "ERROR",
    "message": "Cannot invoke \"java.lang.Iterable.forEach(java.util.function.Consumer)\" because \"typeReports\" is null"
}
```

WORKAROUND (not tested): Debug dhis2-core and try to find error or ~~if it does not fail instead of POST to metadata, use [POST to documents](https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/metadata.html#webapi_documents) as it's done in Reports > Resources in DHIS2~~ It fails randomly with the same error, then test this fix: https://github.com/dhis2/dhis2-core/pull/17846

UPDATE: this PR https://github.com/dhis2/dhis2-core/pull/17846 does not fix anything, it only sends error with message "Post-condition was null" using this function:


```
  /**
   * Should be called after a {@link #runStage(Callable)} or {@link #runStage(Object, Callable)} or
   * on of the other variants in case the returned value may be null but never should be null in
   * order to be able to continue the process.
   *
   * @param value a value returned by a {@code runStage} method that might be null
   * @return the same value but only if it is non-null
   * @param <T> type of the checked value
   * @throws CancellationException in case the value is null, this is similar to starting the
   *     cancellation based exception that would occur by starting the next stage except that it
   *     also has a message indicating that a failed post condition was the cause
   */
  @Nonnull
  default <T> T nonNullStagePostCondition(@CheckForNull T value) throws CancellationException {
    if (value == null) throw new CancellationException("Post-condition was null");
    return value;
  }
```

UPDATE: document with findings: https://docs.google.com/document/d/1zTG9jwbrJwqtLjCc7jkQoLRn0EU9zISuW4yoZjIuPtI/edit?usp=sharing

### Matias

#### DHIS2 Core and Core apps fork maintenance

- Versioning
  - Previously: `upstream/patch/{version}` -> `deploy/widp/{version}` -> cherry-pick, apply patches (if already in upstream, close PR)
  - Now: `deploy/widp/{previousVersion}` -> `deploy/widp/{version}` -> cherry-pick, only apply missing patches
  - Problems: this branching model diverges from what I see it is being done in upstream (i.e. `2.41` -> `patch/2.41.5` -> apply version strings and sometimes other commits)
- Patch management
  - Previously we had one PR open per issue, with title tagged with instance name. After each release, cherry-pick and re-apply these changes.
  - Now: the PR is merged
  - Problems I see: We lose track and visibility of the custom changes applied. What happens if we move to a new major?
  - Problem we had: too many open PRs, can be chaotic
- Squash discussion
  - I had two feature branches: `backport-email-2fa` and `sms-2fa`, forked from `2.41.3.1`
  - I had to reapply these changes into `2.41.4.2` and then to `2.41.5`.
  - One branch is a collection of cherry-picks from 2.42 with multiple manual resolutions and changes. Other is pure new implementation. 
  - I thought it was a good idea to keep the `deploy/widp/2.41.5` history clean and squash all those commits into one per branch/feature. 
  - I don't see how this can be problematic, since we own these branches, is not that I'm squashing or rewriting upstream history.
  - [2.41.5-squash](https://github.com/EyeSeeTea/dhis2-core/tree/deploy/widp/2.41.5-squash) vs [2.41.5](https://github.com/EyeSeeTea/dhis2-core/tree/deploy/widp/2.41.5)
- Nice git feature to know about for this kind of work: [git rerere](https://git-scm.com/docs/git-rerere)

### Geonina
Personal experience with Aider:
- Strengths: 
    - when dealing with minor edits in legacy code and multi-file edits
    - model agnostic, even has a copy paste model where Aider copies the prompt it uses so you can paste in an LLM chat and then paste the response back to Aider to perform necessary updates.

- Weakness: Token cost awareness can **disrupt flow** if you are constantly watching usage

- Final recommendation: For developers with high familiarity with the code base

A quick setup guide [here](https://github.com/EyeSeeTea/know-how/wiki/Tools)

### Eduardo

1. What's the reason custom templates in Bulk Load only allow selecting one org. unit? https://github.com/EyeSeeTea/Bulk-Load/blob/development/src/webapp/components/template-selector/TemplateSelector.tsx#L316. 

UPDATE: Not really a limitation here, we can add a new option per custom template. "Allow multiple org. units" set to "false" by default. to avoid introducing breaking changes.

2. In user-extended we're exposing [`authorities` in the domain](https://github.com/EyeSeeTea/user-extended-app/blob/development/src/domain/entities/User.ts#L37), but we're only using these to know if the user can perform certain actions through methods:

```ts
export const isSuperAdmin = (user: User): boolean => {
    return user.authorities.includes("ALL");
};

export const hasReplicateAuthority = (user: User): boolean => {
    return _.some(user.authorities, authorities => authorities.includes("F_REPLICATE_USER"));
};
```

Proposal: Since `authorities` is a DHIS2 concept we can remove from the domain and add `isSuperAdmin` and `canReplicateUser` properties instead.

```ts
// User.ts
type User = {
  ...,
  isSuperAdmin: boolean;
  canReplicateUser: boolean;
}
```

and generate these values in the implementation `UserD2ApiRepository`

```ts
export class UserD2ApiRepository {

  private toDomainUser(input: ApiUserWithAudit): User {
    return {
      ...input,
      isSuperAdmin: input.authorities.includes("ALL"),
      canReplicateUser: _.some(input.authorities, authorities => authorities.includes("F_REPLICATE_USER"));
    }
  }

}
```

### Nazar

Due to WIDP Cybersecurity tasks we looked into a way to prevent leaking credentials.
Two tools were tested, `Trivy` and `Gitleaks`. In the end `Trivy` was picked due to being potentially more versatile and having a less bothersome license process.

For now we have a pre-commit husky hook that will check the staged files for `VITE_DHIS2_AUTH = user:pass`, if the value is not `admin:district` the commit will fail.
To avoid the commit from being too verbose the staged files are copied to a tmp folder from where the scan is executed, otherwise we get:

```
Report Summary

┌────────┬──────┬─────────┐
│ Target │ Type │ Secrets │
├────────┼──────┼─────────┤
│   -    │  -   │    -    │
└────────┴──────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)
```

for each file in the commit. After the scan the tmp folder is deleted.

If the scan gets any hits the commit is aborted and a report is printed:

```
Report Summary

┌────────┬──────┬─────────┐
│ Target │ Type │ Secrets │
├────────┼──────┼─────────┤
│ .env   │ text │    1    │
└────────┴──────┴─────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


.env (secrets)

Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

HIGH: dhis2 (vite-dhis2-auth)
════════════════════════════════════════
Hardcoded VITE_DHIS2_AUTH credential
────────────────────────────────────────
 .env:5 (offset: 81 bytes)
────────────────────────────────────────
   3   
   4   VITE_DHIS2_BASE_URL=https://dev.eyeseetea.com/play
   5 [ *********************************
   6   
────────────────────────────────────────

```

To use this hook you need to have `trivy` installed, see: [Trivy Installation](https://trivy.dev/latest/getting-started/installation/)

## Meeting 2025/08/26

### Jorge

Routes endpoint with parameters like `filter=id:in:[id1,id2]` do not work, it return httpBadRequest 400 because the filter value arrives with double encoded characters. Reported by us: https://dhis2.atlassian.net/browse/DHIS2-20010 

### Arnau

https://github.com/EyeSeeTea/dhis_tally_sheets

Review from Oslo:

> Fwd: DHIS2 App Hub Submission - HMIS Tally sheets Review

- **App name**: Remove "HMIS".
- **App icon**: Meets requirements but should better reflect app functionality.
- **Documentation**: Add short workflow explanation (datasets → Excel generation).
- **Performance**: Address commented concerns (dataset caching, selection handling).
- **Future**:
  - Add DHIS2 v42 support.
  - Gradually migrate from `@eyeseetea/d2-ui-components` & Material-UI → `@dhis2/ui`.

## Meeting 2025/08/12

### Arnau

[Follow-up of last Ina intervention] Confirmed that PATCH operations are the way to go; this one follow a standard RFC, the other PATCH (additions/removals) will be removed. More details: https://app.clickup.com/t/8699d5xgj?comment=90120145652921

Update:
- https://github.com/EyeSeeTea/d2-api/pull/176
- https://github.com/EyeSeeTea/user-extended-app/pull/322

### Matias

D2Api userCredentials removed from user -> This impacts d2-api. Schemas for 2.41 and 2.42 should be created, check that it's ok.

### Geonina
Codex PR review in training-app was able to give insightful feedback that also affects home-page-app.
Could be good practice to have codex perform PR reviews especially on bigger PRs. Not all feedback will be useful but it can **potentially catch functional errors that manual reviewing won't.**

For reference: https://github.com/EyeSeeTea/training-app/pull/220#issuecomment-3177704547 

## Meeting 2025/07/29

### Ina

I observed different behaviors when adding users to user groups via various methods in **2.41**:

Using the **DHIS2 User App**:

Adding a user to a user group or a user group inside a user:

The **lastUpdated** field of the user group **is updated and audit log saved**.
This behavior aligns with partial updates as per DHIS2 API documentation.
<img width="1562" height="185" alt="Captura desde 2025-07-11 09-13-52 (1)" src="https://github.com/user-attachments/assets/3efa30bf-b49f-431e-be0b-aaecdc41d42b" />

(User App → User)
https://portal-uat.who.int/dhis2/api/41/users/CWiDGgaocMv 

PATCH payload method:
[{"op":"add","path":"/userGroups","value":[{"id":"UmSnxmr4LE0"},{"id":"xkqIMftyWVk"}]},{"op":"add","path":"/attributeValues","value":[]}]

Doc:
https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/metadata.html?h=develop#webapi_partial_updates 


But **User Extended App**:

When adding a user to a group: The lastUpdated field of the user group does not change, **No entry appears in the audit log.**

https://portal-uat.who.int/dhis2/api/userGroups/UmSnxmr4LE0/users 

Post Payload format:
{  "additions": [{      "id": "CWiDGgaocMv"    } ]}

<img width="1387" height="155" alt="image (3) (1)" src="https://github.com/user-attachments/assets/5d51c458-c719-485a-823b-e0664f7f08ba" />

Doc:
https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/metadata.html?h=develop#webapi_collections_adding_removing_objects_single_request 

Update:
- https://github.com/EyeSeeTea/d2-api/pull/176
- https://github.com/EyeSeeTea/user-extended-app/pull/322

### Ana

* Some params and pagination missing in `analytics/enrollments/query` endpoint in d2-api: https://github.com/EyeSeeTea/d2-api/pull/172
* Documentation: https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/analytics.html#webapi_enrollment_analytics_query_parameters

### Geonina
* Excel files store evaluated results of formulas and can be accessed programmatically (`xlsx-populate`)
* LibreOffice automatically evaluates formulas upon opening file. Just need to save.
* MS Office doesn't do it automatically for all cells. Would need to press F9 then save. (STILL NEED TO CONFIRM)

### Matias

* Need a strategy for upgrading app dependencies (packages, node). I ran into multiple issues when trying to do so.
  * Let's take a more gradual approach, begin by updating to Node 18 or 20 first.

## Meeting 2025/07/15

### Ana

- Error in dep-check hook: https://github.com/EyeSeeTea/dhis2-app-skeleton/blob/master/.githooks/dep-check

```
1 file changed, 1 insertion(+), 1 deletion(-)
./.githooks/dep-check: 3: function: not found
./.githooks/dep-check: 5: Syntax error: "}" unexpected
husky - post-merge hook exited with code 2 (error)
```

- PR with improvement: https://github.com/EyeSeeTea/dhis2-app-skeleton/pull/104

### Ina

Keep in mind that using `metadatasync-server` as a script, rather than as a standalone long-running process, might be easier to maintain and operate. Problematic cases:

* Rules that do not get updated (appears fixed, but took time to develop)
* Datastore values that remain outdated
* Server errors that leave the script in a semi-dead state
* Rules that do not get updated (looks already fixed but take a while develop it)

When executed via cron, the script runs every N minutes and loads all server variables at that specific moment.
If we adopt this approach, we would likely need to revise how the green icon status is displayed in MetadataSync to better reflect the script-based execution.

Current setup in `metadata-sync`:

We are currently using a scheduler application, kept alive with Supervisor. This approach has some drawbacks:

* Changes in instance configurations may not be automatically reloaded by the scheduler
* We are responsible for maintaining the scheduler, including timing, retries, and failure handling
* We need to monitor the scheduler process to ensure it's running (e.g., via Supervisor)

Cron-based alternative:

Instead of relying on the scheduler app, we could use cron entries (e.g., files under `/etc/cron.d/`) that directly call scripts in our applications. This would reduce complexity and make the system more transparent and easier to monitor.

## Meeting 2025/07/01

### Matias

DHIS2 Backend Team Way of Work: Useful resource for working with the DHIS2 core backend. Includes guides, coding best practices, conventions, documentation. [Link](https://github.com/dhis2/wow-backend/tree/master)

### Eduardo

[In v40](https://play.im.dhis2.org/stable-2-40-8/) you can duplicate `eventVisualizations` using the `POST /eventVisualizations` endpoint:

- User "A" creates a private visualization (`kUDSYDORl0l`) (no users/groups in sharing)

![image](https://github.com/user-attachments/assets/dfe0d49d-ddf0-400f-99e9-fdf26d5c8cca)

- Then user "B" can't get the visualization by using the metadata endpoint `GET /metadata?filter=id:eq:kUDSYDORl0l`, but have full access to the information using the endpoint `GET /eventVisualizations/{kUDSYDORl0l}`

```json
{
  "name": "PRIVATE_EVENT_VISUALIZATION",
  "id": "gkPX1xMWEU1",
  "createdBy": {
    "id": "uXEPz1BqxRs",
    "code": null,
    "name": "John Traore",
    "displayName": "John Traore",
    "username": "admin"
  },
  ...
}
```

If you modify the `createdBy` attribute and set the current user credentials:

```json
{
  "name": "PRIVATE_EVENT_VISUALIZATION",
  "id": "gkPX1xMWEU1",
    "createdBy": {
    "id": "uXEPz1BqxRs",
    "code": null,
    "name": "Guest User",
    "displayName": "Guest User",
    "username": "guest_user"
  },
  ...
}
```

then `POST /eventVisualizations` you will get an 201 CREATED response:

```json
{
    "httpStatus": "Created",
    "httpStatusCode": 201,
    "status": "OK",
    "response": {
        "responseType": "ObjectReport",
        "uid": "gkPX1xMWEU1",
        "klass": "org.hisp.dhis.eventvisualization.EventVisualization",
        "errorReports": []
    }
}
```

now `GET /eventVisualizations/{kUDSYDORl0l}` throws error: 

```json
{
  "httpStatus": "Conflict",
  "httpStatusCode": 409,
  "status": "ERROR",
  "message": "More than one entity found for query"
}
```

## Meeting 2025/06/17

### Arnau

Interface with external services (DHIS2 instances or any other kind of API) through "Routes":

API docs: https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-240/route.html

App: https://play.im.dhis2.org/dev/apps/route-manager

### Ana

Improve testing in Metadata Sync: https://github.com/EyeSeeTea/metadata-synchronization/pull/1013/files#diff-1f0093ea663ae6398a8babb40b517951552a0b15b065a107e3ec76fb4c381b8c

- Data needed for the test in json files or create fixtures to keep the file cleaner and more readable
- Be more explicit instead of use anything()
- Responses can be defined as arrays

```
// DATA
const usersFixtures = {
    user1: {
        id: "user1",
        name: "User 1",
        email: "user1@email.com",
    },
    user2: {
        id: "user2",
        name: "User 2",
        email: "user2@email.com",
    },
};

// RESPONSES
const responsesFixtures = [
    {
        response: [{ users: [usersFixtures.user1, usersFixtures.user2] }],
        request: { ids: [usersFixtures.user1.id, usersFixtures.user2.id] },
    },
];
```

### Eduardo

- Support for personal access tokens in d2-api https://github.com/EyeSeeTea/d2-api/pull/169
- Duplicated header bar in v42

![image](https://github.com/user-attachments/assets/07b983e9-0b9d-4efc-b169-cc0ce79734d0)


### Matias

Maintenance of forks. Conventions and standard procedures to be defined and documented?
  - DHIS2 core and apps mostly, includes backports of bugfixes and custom fixes or features.
  - In some cases we have one fork per install. 
  - Versioning: `{upstreamVersion}-eyeseetea-fork-{forkVersion}` e.g `2.41.4-eyeseetea-fork-1`
  - Branches / Tags: 
    - `deploy/{install}/{upstreamVersion}` branches
    - tag `deploy/{install}/{current}`
    - tag `{upstreamVersion}-eyeseetea-fork-{forkVersion}`
  - Handling PRs (we keep PRs open in core, but we merged them in capture)
  - Contributing upstream

### Geonina
- `userCredentials` is going to be flattened with user but querying via `userCredentials` has more backwards compatibility due to inconsistencies in 2FA prop name.

- v2.39 → `user.twoFA`                 `user.userCredentials.twoFA`
- v2.40/1 → `user.twoFactorEnbled`  `user.userCredentials.twoFA`
- v2.42 → supposedly in `user.twoFactorEnabled` since `userCredentials` is removed but [schema](https://play.im.dhis2.org/stable-2-42-0/api/schemas/user.json) doesn't show either fields

## Meeting 2025/06/03

### Geonina & Ana

Problem:
We have on ZEBRA some use cases that update things in different steps, for example: https://github.com/EyeSeeTea/zebra-dev/blob/development/src/domain/usecases/utils/disease-outbreak/SaveDiseaseOutbreak.ts
save diseaseOutbreakEvent > save saveIncidentManagerTeamMemberRole > delete cases file > save new cases file

If the internet is very slow and a timeout occurs at any point during one of the steps, the data becomes corrupted. What would be the best way to prevent this from happening?

Scenarios:
1. updating same metadata where we can use the same endpoint (i.e. `api.tracker.post`) - possibly build the payload and do a bulk update but not sure how that plays with clean arch
2. different endpoints

Some random notes (from the meeting):

Workflow:
```
a -> b -> c -> d
error on C
actions: rollback:b -> rollback:a
```

(Note that rollback actions may also fail)

1) Having RootEntity + RootEntityRepository: a -> b -> c -> d (1 single method in the data repository)
2) Mitigation -> retries mechanism in the app
3) Script: check the integrity of data + apply fixes
4) Make the data repositories a "session" with a final single session.commit [Geonina]. This only works if all the involved calls are of the same type (tracker.post, metadata.post)

### Arnau

New versions of DHIS2 have introduced a bug with the processing of manifest.webapp. Now the manifest.webapp endpoint returns the file unprocessed. So now href="*" instead of the base URL of the instance. Our apps use that "*" feature, so they do not load. For more details, see: https://app.clickup.com/t/86997dg15

## Meeting 2025/20/05

### Arnau

#### Heads-up: Data Entry in DHIS2 v42

The new Data Entry app (React)—which will be the only data entry interface shipped in DHIS2 v42—completely removes support for JavaScript in custom forms.

This has important implications for several of our tools, particularly d2-autogen-forms, and likely other related projects.

Preliminary Analysis: Adrián, Miquel, and I did a quick review, and Eduardo also contributed with his own analysis. We will need to create our app (or customize the official).

https://community.dhis2.org/t/retirement-of-the-old-data-entry-app-and-the-tracker-capture-app-in-v42/64852

#### Heads-up: Common Rule engine for all platforms.

DHIS2 team announced that web Capture App is adopting the shared Kotlin-based rule engine already used by the Android App and back-end API:

https://community.dhis2.org/t/capture-app-update-announcing-a-unified-rule-engine-in-v42/64929

### Geonina
For projects that have failing actions due to depreciated `actions/cache@v2`, we can start using the shared workflow. This is to standardize our workflows and future updates are automatically applied to projects that use it. 

Notes:
- requires project to have `.nvmrc`
- public repos use github runners and private repos use our self-hosted runner
- for custom apps, discuss with PM

- Workflows: https://github.com/EyeSeeTea/github-workflows
- Reference to overriding runner: https://github.com/EyeSeeTea/central-planning-reporting/blob/development/.github/workflows/main.yml
- Projects without localize: https://github.com/EyeSeeTea/central-planning-reporting/blob/development/.github/workflows/main.yml

## Meeting 06/05/2025

### Arnau

https://github.com/EyeSeeTea/central-planning-reporting/pull/410

Deployed DHIS2 apps contain the revision (latest git commit + diff hash, if any) in index.html for easy inspection (not possible not add it in manifest.webapp, as DHIS2 keeps only known properties)

### Ana + Matias

Clean architecture: implementation of multiple optionSets in a set of custom Forms for Glass (see https://github.com/EyeSeeTea/glass-dev/commit/3995a42025f3b66bf1a2c3a1ea5400cc0bfefa4a for latest implementation). What is the approach to implement this, correctly representing business entities, while avoiding code duplication and performance issues. 

Discussed with Jorge:

- One business entity per Option is preferred to model the domain. One big Options entity is discouraged to avoid coupling.
- This way persistence is abstracted and can be changed later.
- Optimizations can be made at the repository level, while it does not affect the business layer. Beware of premature optimization.
- The solution to avoid duplicating code is to create a base class in the data layer or a common function to call from the repositories. The problem is always solved in the layer where you have it, in this case in the data layer, so that the domain does not know about it.

### Eduardo

Clean Architecture: Best way to implement matomo and google analytics is keeping all the code in the presentation layer so it's not necessary to have entities, repositories and data implementations. You can see the full implementation [in this PR](https://github.com/EyeSeeTea/home-page-app-dev/pull/43)

## Meeting 22/04/2025

### Arnau

https://github.com/EyeSeeTea/dhis2-app-skeleton/pull/102
[feature] Upgrade node + libraries

Pending: react/vite, because of material-ui v4 -> v6/v7 (https://mui.com/blog/material-ui-v7-is-here/)

### Jorge

MetadataSync an error to sync dashboard with map. It seeems a bug in dhis2 trying create an existed user in destination.

However, I've found a workaround to avoid it

1 - Remove owner and share settings to sync

https://github.com/user-attachments/assets/5f74737a-781f-42da-9730-a76f78745b55

Furthermore, there is a case where syncing a dashboard with map works without remove owner and shared preferences. If another user has created the map

https://github.com/user-attachments/assets/54048ee0-bda3-4919-83f0-56aff0e29af7

Nacho: Typically, it's good to sync before the visualizations than the dashboard.

## Meeting 08/04/2025

### Ana

Clean architecture: implementation of import file and export file in metadata-skeleton (check https://github.com/EyeSeeTea/dhis2-metadata-skeleton/pull/1)
- Import file: first import file to get data (outside domain) and pass that data to usecase to process data + export processed data (save)?
- Export file: in usecase process data and export processed data in reposiroty (save)?

To be discussed with Jorge.

- In this case import and export can be inside the use case as the app domain is import data (get) + process data (it seems that the processing is to remove duplicate metadata based on the id) + export data (save).
- The use case has to be in charge of 3 steps: get + process + save. Get and save are part of a repository, so in case of changing the part of importing data from jsons and exporting it to another json, this is a change that is reflected only in the repository not in then domain. 

### Arnau

Recover the standard width of browser scroll bar (Chrome), which is overridden by Material UI:

https://github.com/EyeSeeTea/central-planning-reporting/pull/404

## Meeting 25/03/2025

### Arnau

Good news from the Typescript team: they are currently porting (not rewriting) the TS compiler to Go (now it's TS), and they are getting ~ 10x compilation speed-ups in real codebases: https://devblogs.microsoft.com/typescript/typescript-native-port/

**Roadmap:** The TS-based codebase will continue development into the 6.x series. When the native codebase has reached sufficient parity with the current TypeScript, they will release it as TypeScript 7.0. 

### Eduardo

- Currently, d2-api throws an error for [HTTP status codes ≥ 300 and exposes an error instance](https://github.com/EyeSeeTea/d2-api/blob/master/src/data/FetchHttpClientRepository.ts#L102) that makes it difficult to retrieve the complete DHIS2 error in our applications. To access the full error details, you'll need to perform an explicit type cast.

```ts
this.api.metadata.post({ dataSets: [] })
  .map(() => {
    // success
  }).mapError(error) => {
    // any >= 400 http status
    const error = err as unknown as MapError;
    const errorResponse = error?.response?.data?.response;
    if (!errorResponse) throw new Error(err.message ?? "Unknown error");

    const errorMessage = getErrorFromResponse(errorResponse);
    throw new Error(errorMessage);
}

type MapError = { response: MapErroResponse; };

type MapErroResponse = { data: ErrorResponse | undefined; };

type ErrorResponse = { response: MetadataResponse; };
```

- Remove RxJS from d2-ui-components to potentially reduce our build size by 800KB. Currently, it’s only used in 3 components:

  - [UserSearch.jsx](https://github.com/EyeSeeTea/d2-ui-components/blob/development/src/sharing/UserSearch.jsx#L3)
  - [OrgUnitTree.component.js](https://github.com/EyeSeeTea/d2-ui-components/blob/33b98bbefe1a88742a36120aec7bc906460ebd65/src/org-unit-tree/OrgUnitTree.component.js#L6)
  - [MultiSelector.jsx](https://github.com/EyeSeeTea/d2-ui-components/blob/33b98bbefe1a88742a36120aec7bc906460ebd65/src/multi-selector/MultiSelector.jsx#L4)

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

Email entity:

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

## Meeting 14/01/2025

- Sneha: 1) she has prepared a visual class diagram with clean arch for zebra. 2) zebra dhis2 update 2.38 -> 2.41, how to test? only integration test can catch this (we typically only have units) 3) dataStore big value size, what to do? maybe segmentation acrosss different keys? also, check the latest DHIS2 changes (pagination) to see if something is relevant. Check also https://docs.dhis2.org/en/develop/using-the-api/dhis-core-version-241/data-store.html#partial-update-experimental

- Eduardo: d2-api new tracker instances object in 2.41 is now trackedEntities/events/enrollments (transparently)
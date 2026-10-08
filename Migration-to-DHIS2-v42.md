## App URLS

Apps now have a new main URL. For example, Capture App main URL is now https://play.im.dhis2.org/stable-2-42-4/apps/capture. If we check the page components, we see that we have the header plus an iframe that points to the old URL (+redirect=false): https://play.im.dhis2.org/stable-2-42-4/dhis-web-dashboard/index.html?redirect=false 

Note that when we use apps in iframes within our applications, we can keep using the old URL but we need to add the `redirect=false` query string, otherwise it will redirect to the main URL app.

## d2-api

The development of d2-api will continue from now on with a single-branch targeting approach (version 42.x.y will target the latest DHIS2 42). For now, we have a work‑in‑progress branch for v42: https://github.com/EyeSeeTea/d2-api/pull/184

## Double Header issue

See this PR as reference: https://github.com/EyeSeeTea/dhis2-app-skeleton/pull/107

## User API: `userCredentials` Removed

The nested `userCredentials` object is merged into the user object:

**Before:**
```json
{
  "firstName": "John",
  "userCredentials": {
    "username": "jdoe",
    "userRoles": [{ "id": "abc123" }]
  }
}
```

**After:**
```json
{
  "firstName": "John",
  "username": "jdoe",
  "userRoles": [{ "id": "abc123" }]
}
```

## Tracker API: `orgUnit` param removed

`/api/tracker/trackedEntities?orgUnit=...` no longer works, use `orgUnits=...` instead. There are some other renames like that. `d2-api` will signal the problem, but be aware of Capture plugins that do not use `d2-api`.

## Authority renames

Some app authorities were renamed, so users whose roles still have the old authority silently lose access to the app (superusers are not affected, so it's easy to miss):

- `M_linelisting` -> `M_dhis-web-line-listing`
- `M_dhis-web-dataentry` -> `M_dhis-web-aggregate-data-entry` (the old Data Entry app is replaced by Aggregate Data Entry)

## Program stages: "Block entry form after completed" is enforced

The API now enforces this program stage setting. Any app that updates completed events gets:

```
409 - Event <uid> is completed and its ProgramStage blocks the entry form after completion
```

## Data elements with `valueType=USERNAME` are broken

Saving a value of type `USERNAME` fails with ``Username `x` could not be found`` even if the user exists (`UsernameValueTypeSupplier`). Workaround: use `valueType=TEXT` (but we lose the username widget and its validation).

## Analytics performance

Analytics generation is slower. Example in Samaritans OCC: ~4 min with `lastYears=3` on v42, while it took ~3 min for all years on v40.
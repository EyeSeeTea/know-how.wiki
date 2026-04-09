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
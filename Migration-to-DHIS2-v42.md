## App URLS

Apps now have a new main URL. For example, Capture App main URL is now https://play.im.dhis2.org/stable-2-42-4/apps/capture. If we check the page components, we see that we have the header plus an iframe that points to the old URL (+redirect=false): https://play.im.dhis2.org/stable-2-42-4/dhis-web-dashboard/index.html?redirect=false 

Note that when we use apps in iframes within our applications, we can keep using the old URL but we need to add the `redirect=false` query string, otherwise it redirects to the main URL app.



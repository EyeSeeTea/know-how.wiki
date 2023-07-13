# d2-api 

- [Presentation](https://docs.google.com/presentation/d/1Vw15f0nfhltUZedlpsbWHu8aX59MufkFM2Mcca_6NV8/edit?usp=sharing)

## Goals

- Use of @eyeseetea/d2-api.
- How to run and debug JS/TS scripts with Node.
- Tools: How to use curl to access the DHIS2 API and `jq` to indent and process responses.

## Requirements

- Debian/Ubuntu: `apt install curl jq`
- Nodejs 16: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04
- Source: https://github.com/EyeSeeTea/coding-dojo. `git checkout -b dev/YOUR-NAME`, `yarn install`, `yarn start`.

## Scripts

- How to create scripts in CRA projects: Use `src/scripts/example.ts` as template for new scripts. See also `src/scripts/tsconfig.json` and compare with the one in the root.
- How to run TS scripts: `$ npx ts-node src/scripts/example.ts -u "https://admin:district@dev.eyeseetea.com/play"`
- Scripts can be added to package.json.
- Scripts use type-safe library cmd-ts to parse arguments (https://cmd-ts.vercel.app/)
- How to debug JS scripts con node: `$ node --inspect-brk scripts.js`
- How to debug TS scripts con ts-node: `$ TS_NODE_COMPILER_OPTIONS='{"module":"commonjs"}' node --inspect-brk -r ts-node/register script.ts`  

## API

- DHIS2 API: https://docs.dhis2.org/en/full/develop/dhis-core-version-master/developer-manual.html
- d2-api: https://github.com/EyeSeeTea/d2-api, https://www.npmjs.com/package/@eyeseetea/d2-api
- d2-api implemented modules: https://github.com/EyeSeeTea/d2-api/blob/master/src/api/d2Api.ts
- API metadata get: See how to get fields (specific filters, :all, :owner, nested fields), how to filter. Use curl for the same request. Do with TS script and curl+jq.
- API metadata post. Check always the status of the response. Same with `curl -H "Content-Type: application/json" -u admin:district -d@metadata.json URL/api/metadata`
- What if an endpoint is not implemented in d2-api? `const data = await api.request<ExpectedResponse>({ method: "get", url: "/system/info.json" }).getData()`.
- Use of type helper `MetadataPick` in the data layer. An example: `type D2User = MetadataPick<{ users: { fields: typeof usersFields } }>["users"][number] )`
- How to add new features to d2-api: in d2-api -> `yarn link` + `yarn build --watch`. In project: `yarn link @eyeseetea/d2-api`.
- To share requests with another developer: Chrome/Firefox -> devtools -> Network -> right-click on request -> `Copy as cURL`. Or to save a full session (Network tab -> Export as HAR).
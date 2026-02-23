# Setup
* Prepare
  * Project name ("name")
  * google apps script id ("id")
* rollup.config.js
  * `input: "./src/start.ts",` ← choose entrypoint file
* .clasp.json.dev, .clasp.json.prod
  * `{"scriptId":""}` ← id of dev / prod script project
* package.json
  * `"name": "project name"` ← name
  * `"version": "1.0"` ← version?
* `yarn install` to get modules
* If project has dependencies / scopes, do `yarn init_pull:dev` to get updated appsscript.json (remove unused js file or move to src)
# Usage
* build ts → js locally: `yarn run build`
* build & deploy to script id specified in .clasp.json.dev: `yarn run deploy:dev`
* build & deploy to script id specified in .clasp.json.prod: `yarn run deploy:prod`
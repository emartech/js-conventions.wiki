## Github
* Create a repository
* Add `Deployer` team with write access 

## NPM
* `npm init`
* `npm publish`
* `npm install semantic-release --save-dev`
* add semantic-release as `semantic-release` script to your `package.json`

```json
"scripts": {
    "test": ...,
    "prepublish": "npm test && npm run build",
    "semantic-release": "semantic-release pre && npm publish && semantic-release post"
}
```
* add release to your `package.json`

```json
"release": {
    "verifyConditions": {
      "path": "./node_modules/semantic-release/dist/lib/plugin-noop.js"
    }
}
```
* remove `version` property from your `package.json`
* add git+ to your repository url in `package.json`
```json
"repository": {
    "type": "git",
    "url": "git+https://github.com/emartech/YOUR_PROJECT.git"
  },
```
* add `emarsys-deployer` as collaborator in `npmjs.com`

## Codeship
* create a new project
* add a new script deployment to your master branch with the following content

`
CI=true NPM_TOKEN=EMARSYS_NPM_TOKEN GH_TOKEN=EMARSYS_GITHUB_TOKEN npm run semantic-release
`
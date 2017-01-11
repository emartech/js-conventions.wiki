## Github
* Create a repository
* Add `Deployer` team with write access (otherwise Github API will fail with a 404 response), because `emarsys-deployer` user needs write access to the repository (after `npm publish` to push the release notes to Github)

## NPM
* `npm init`
* `npm install semantic-release --save-dev`
* add semantic-release as `semantic-release` script to your `package.json`

```json
"scripts": {
    "test": ...,
    "prepublish": "npm test && npm run build",
    "semantic-release": "CI=true semantic-release pre && npm publish --access public && semantic-release post"
}
```
* add release to your `package.json`

```json
"release": {
    "verifyConditions": {
      "path": "./node_modules/semantic-release/src/lib/plugin-noop.js"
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

## Codeship
* create a new project
* add a new script deployment to your master branch with the following content

```bash
npm run semantic-release
```
* add environment variables NPM_TOKEN and GH_TOKEN to the pipeline
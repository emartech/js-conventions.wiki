* Create a Github repository
* Add `Deployer` team to your project with write access 
* Clone
* npm init
* npm install semantic-release --save-dev
* add semantic-release as script to your package.json

`
"scripts": {
    "test": ...,
    "prepublish": "npm test && npm run build",
    "semantic-release": "semantic-release pre && npm publish && semantic-release post"
}
`
* add release to your package.json

`
"release": {
    "verifyConditions": {
      "path": "./node_modules/semantic-release/dist/lib/plugin-noop.js"
    }
}
`

* add `emarsys-deployer` as collaborator to the project in npmjs.com
* create a new project in codeship
* add a new deployment to your master branch

`
CI=true NPM_TOKEN=EMARSYS_NPM_TOKEN GH_TOKEN=EMARSYS_GITHUB_TOKEN npm run semantic-release
`
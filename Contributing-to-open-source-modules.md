## Adding changes

* open a new branch
* add features here, commit using the Angular commit style (https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#type)
* push to the origin
* open a pull-request
* wait for at least +1/lgtm
* rebase the changes back to master, close the PR **without merging**

## Publishing to NPM

* 0. all changes are committed
* 1. git fetch tags to get the existing tags (changelog generator needs it), see alias below
* 2. run `ccl` to generate changelog:
  * 2.1 https://www.npmjs.com/package/conventional-changelog install it globally `npm i -g conventional-changelog`
  * 2.2 add `alias ccl='git fetch --tags && conventional-changelog -i CHANGELOG.md -o CHANGELOG.md'` to `~/.bash_profile` for quick access
* 3. git commit your changes, for example: `git commit -am 'chore(changelog): updating the changelog'`
* 4. bump version using `npm version`, for example: `npm version patch -m 'chore(package): bumping version to %s'`
* 5. push your changes to master `git push origin master` and `git push origin master --tags`
* 6. Create release via GitHub interface: https://github.com/emartech/PROJECT-NAME/releases
  * 6.1 tagging is not enough, because GH's release api uses `releases`. Tag doesn't tell anything about which one is the latest release
  * 6.2 use `v1.2.3` format as release name
  * 6.3 optional but nice to fill out description with one sentence
* 7. `npm publish` if it is public
  * 7.1 **DO NOT PUBLISH PRIVATE PACKAGE AS PUBLIC**
  * 7.2 always add `private: true` to `package.json` if it's missing and for internal use only
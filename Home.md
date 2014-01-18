# bin.Calc wiki
Project page and source-code: https://github.com/mugifly/bin.calc

## Help

* [binCalc_Help](wiki/binCalc_Help)

## Development document

* [ApplicationSpecification](wiki/ApplicationSpecification)

## Repository model
Most referred to: http://keijinsonyaban.blogspot.jp/2010/10/successful-git-branching-model.html

#### Branches
https://github.com/mugifly/bin.calc/branches
* **"master"** - Latest master released branch. (branching from: "release" )
    * **"hotfix-\<next-minor-version\>"** - Bug fix branch. (merge to: "master" and, "develop" or "release" if it exists. )
* **"develop"** - Latest development branch.
    * **"issue_\<Issue id\>"** - Enhancements implement branch. (merge to: "develop")
    * **"\<feature\>"** - Other enhancements implement branch. (merge to: "develop")
* **"release"** - released soon branch. (branching from: "develop" , merge to: "master")

#### Tags
https://github.com/mugifly/bin.calc/tags
* **"\<version\>"** - released version tag (ex: "1.2")


```
# initialise new project package environment
npm init
PIPENV_VENV_IN_PROJECT=1 pipenv install

# install major version of package P (and dependencies)
npm i P@1
pipenv install --selective-upgrade "P<2"

# uninstall package (and unused dependencies)
npm uninstall P
pipenv uninstall P && pipenv clean

# install all packages required for the project
npm i
pipenv install

# deploy locked packages
npm ci
pipenv sync && pipenv clean

# show versioned dependency tree of installed packages
npm list
pipenv graph

# minor upgrade of one package only
npm up P
# pipenv update --selective-upgrade P # Bugged in version 2018-11-26
pipenv uninstall P && pipenv install --selective-upgrade "P<2" && pipenv clean

# major upgrade of one package only
npm i P@2
pipenv uninstall P && pipenv install --selective-upgrade "P<3" && pipenv clean
```

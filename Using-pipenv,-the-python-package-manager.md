Since version 0.5 of bare-bones, **pipenv** replaces **pip** and **virtualenv** on both the vagrant VM and the staged environment. pipenv is very similar to npm in that it maintains a list of installed packages and their version in a couple of files: **Pipfile** and **Pipfile.lock** (they are often called Pipfiles). Pipfile can be compared to requirements.txt and Pipfile.lock contains the exact versions installed, their hash and all dependent packages.

In your vagrant VM and on the servers, the virtual environment is now located under MYPROJECT/.venv.

Please read the following FAQ and take note of the subtle differences with pip and npm.

## can I use pipenv just like pip?

No! Please read below for more info about basic operations such as installing, removing, upgrading and deploying packages.

Some principles are quite different as well, see some high-level principles in this post:

https://github.com/pypa/pipenv/issues/3428#issuecomment-452551151

## How do activate a virtual environment?

First change to your project directory then call

`pipenv shell` (and leave by calling `exit`)

or

`. .venv/bin/activate` (and leave by calling `deactivate`)

## How do I (un)install python packages?

`pipenv install --selective-upgrade PACKAGENAME`

or, with a version constraint:

`pipenv install --selective-upgrade "PACKAGENAME<2"`

`pipenv uninstall --keep-outdated PACKAGENAME && pipenv clean`

#### Notes:

These commands update your Pipfiles, so no need to modify them manually. 

Please make sure **you do NOT use pip to install/uninstall packages**. If you use pip, the Pipfiles won't be updated.

Without --selective-upgrade, pipenv will lock all packages, that is, it will try to upgrade all packages.

`pipenv uninstall` on its own will not uninstall dependent packages even if they are no longer needed.

`pipenv uninstall --all-dev` will remove all Pipfile packages (even non-dev!) from your virtual env and Pipfile (--all doesn't remove them from Pipfile).

## How do I update virtual environment to the exact same versions defined in the repository?

`pipenv sync && pipenv clean`

This is actually what the fab deployment does to ensure that the server has exactly the same versions as the Pipfile.lock pushed to the repo.

It is also good practice to call that after a git pull to make sure your packages are in line with the repo.

## How do I manually upgrade a package?

`pipenv update --selective-upgrade PACKAGENAME`

This will upgrade the package but within the version constraints defined in your Pipfile. 

NOTE that there seems to be a bug in the current version (2018.11.26) and **ALL packages will be updated**!

If that is an issue for you, you can try the following:

`pipenv uninstall --keep-outdated PACKAGENAME && pipenv install --selective-upgrade "PACKAGENAME<X"`

https://github.com/pypa/pipenv/issues/2412

### notes

* don't forget --selective-upgrade flag otherwise **other unrelated packages will be upgraded**; this counter-intuitive behaviour has been discussed on their repo; See https://github.com/pypa/pipenv/issues/2665
* the upgrade is constrained by packages dependencies & Pipfile;

Please check the package was actually upgraded (using pipenv graph). If it wasn't check your Pipfile and other packages holding them back in Pipfile.lock.

## How do I list installed packages?

* `pip freeze` returns a flat list of all the packages installed in your VE (whether or not they are in Pipfile)
* `pipenv graph` gives you the same list as a dependency tree

## pipenv is not working on the server, why?

pipenv must be installed by root on the server.

`sudo pip install pipenv`

## What about requirements.txt?

pipenv uses a similar file called Pipfile. 

You can convert an existing requirements.txt to Pipfile by doing `pipenv install`, pipenv will read requirements.txt, install its content then create Pipfile and Pipfile.lock. After that make sure you **delete requirements.txt and add Pipfiles to your repository**.

### What about requirements-dev.txt?

Many pipenv commands accepts the -d flag which tells it to work with dev packages. If you do pipenv install -d X, X will be installed in your VE and added to Pipfile but under a separate section called [dev-packages].

## Which files should be in my repo?

Pipfile and Pipfile.lock but .venv should be ignored by git.

## How do I create a new virtual environment and where does it live?

By default pipenv stores VEs under your home folder and remember the association between a VE and a project path. So if you go into a brand new project folder and execute `pipenv install`, pipenv will create a new VE and from that point on each time you call pipenv from within your project dir (or subdir) it will use that VE.

This is good on your local machine but not in a shared set up like a staging environment. The solution for shared instances is to use .venv folder in your project folder. .venv is special folder name that pipenv detects and uses if it exists (like npm does with node_modules).

Here are two possible ways to force pipenv to use .venv
* `mkdir .venv && pipenv install`
* `PIPENV_VENV_IN_PROJECT=1 pipenv install`

bare-bones uses .venv and excludes it from git (see .gitignore).

## pipenv logic

Pipenv uses at least four sources of package information:
* **pypi**: the online repository of python packages;
* **Pipfile**: the top-level packages and the version constraints you want in your project; (pipenv will never try to change those constraints, unless you pass them explicitly, e.g. pipenv install "requests>2")
* **Pipfile.lock**: list of all packages in Pipfile and their dependencies with exact version numbers;
* **VE**: the packages actually installed your virtual environment;

**pipenv lock**: recreate Pipfile.lock from Piplock and pypi. It recalculate highest possible version number of the Pipfile packages and their dependencies taking into account the version constraints in Pipfile AND the dependency constraints between packages (e.g. A requires B < 2).

**pipenv sync**: makes sure your VE contains the exact same packages and number as defined in Pipfile.lock

**pipenv update**: same as pipenv lock && pipenv sync

**pipenv clean**: makes sure your VE doesn't contain any package not defined in your Pipfile.lock

## Other useful commands

`pipenv --rm && rm Pipfile*` will completely remove your VE and Pipfiles

`pipenv update --outdated` will list all installed packages which have newer version in Pypi repository. Note that if there is a version in pypi between your installed version and your Pipfile version constraint, it will give you that instead. Otherwise it will give you the most recent version in Pypi.


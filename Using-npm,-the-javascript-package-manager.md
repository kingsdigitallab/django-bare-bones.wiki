# Introduction

Since bare-bones version 0.5 (Jan 2019) the javascript and css packages are no longer stored in the repository, inside the assets/vendor folder. Instead we use a tool called npm to download and install them inside **node_modules** folder. This supersedes the bower tool and the bower.json file.

The list of required packages is saved in a couple of files in your project: package.json and packages-lock.json. Those files are part of the repository but node_modules isn't. This is because the content of node_modules can be recreated locally based on package.json and package-lock.json.

**The npm tool will keep package.json/package-lock.json updated automatically each time you install or uninstall a package, so you don't need to edit them manually**.

# Django templates

To load the relevant javascript / css files from the django templates, use the following pattern:

`<script src="{% static 'jquery/dist/jquery.min.js' %}"></script>`

**Note the absence of 'vendor' in the path**. The path on disk is MYPROJECT/node_modules/jquery/dist/jquery.min.js .

# Using npm

## how do I install a new css or js package?

`npm i vue`

download latest version of vue.js inside node_modules folder in your project and add vue.js to package.json

To install a particular version:

`npm i vue@1` or `npm i vue@1.2.3`

## how do I know the name of the package to install?

Search for it on the npm website https://www.npmjs.com/ to find documentation and installation instructions. Most javascript and css packages will tell you which package name to use with npm on their website or github page.

## a css / javascript library is not found, how do I fix that?

First try to download all the required packages for your project (based on package.json/packages-lock.json):

`npm ci`

If it is still not there, maybe it's not required yet. Use the following command to see what's installed.

## How can I see which packages are installed?

`npm list`

## How do I uninstall a package?

`npm uninstall vue`

## How can I upgrade a package?

For a minor upgrade e.g. vue 1.0 => vue 1.4

`npm up vue`

For a major upgrade e.g. vue 1 => vue 2

`npm i vue@2`

## How does npm manage versions?

When you install a package, npm uses the latest version by default and stores that exact version number in package-lock.json. When another developer get your modified package-json.json in a git pull and runs npm i, it will install that specific version. The same will happen when you deploy to the servers. This means that by default all the packages are exactly the sames on all the machines: there is no risk of accidental upgrade during deployment and reproducing bugs is much more deterministic.

package.json stores the major version number and **it won't let you make major (i.e. backward incompatible) upgrades without you explicitly asking for it**. See answer to previous question.

## How do I upgrade npm on the VM or server?

First make sure n is installed (`sudo su; sudo npm install n -g; exit`), then run this command:

`sudo n stable`

That doesn't always work, so you might want to try:

`sudo npm install npm@latest -g`

https://stackoverflow.com/a/6237400/3748764

## How to install npm on a server/outside vagrant?

https://www.npmjs.com/package/npm#super-easy-install


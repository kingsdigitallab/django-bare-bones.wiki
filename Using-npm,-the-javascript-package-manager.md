# Introduction

Since bare-bones version 0.5 (Jan 2019) the javascript and css packages are no longer stored in the repository, inside the assets/vendor folder. Instead we use a tool called npm to download and install them inside node_modules folder. This supersedes the bower tool and the bower.json file.

The list of required packages is saved in a couple of files in your project: package.json and packages-lock.json. Those files are part of the repository but node_module isn't. This is because the content of node_modules can be recreated locally based on package.json and package-lock.json.

**The npm tool will keep package.json/package-lock.json updated automatically each time you install or uninstall a package, so you don't need to edit them manually**.

# Django templates

To load the relevant javascript / css files from the django templates, use the following pattern:

`<script src="{% static 'jquery/dist/jquery.min.js' %}"></script>`

**Note the absence of 'vendor' in the path**. The path on disk is MYPROJECT/node_modules/jquery/dist/jquery.min.js .

# Using npm

## how do I install a new css or js package?

`npm i vue`

download latest version of vue.js inside node_modules folder in your project and add vue.js to package.json

## how do I know the name of the package to install?

Search for it on the npm website https://www.npmjs.com/ to find documentation and installation instructions. Most mainstream javascript and css packages will tell you which package name to use with npm on their website.

## a css / javascript library is not found, how do I fix that?

First try to download all the required packages for your project (based on package.json/packages-lock.json):

`npm i`

If it is still not there, maybe it's not required yet. Use the following command to see what's installed.

## How can I see which packages are installed?

`npm list`

## How do I uninstall a package?

`npm uninstall vue`

## How can I upgrade a package?

For a minor upgrade e.g. vue 1.0 => vue 1.4

`npm up vue`

For a major upgrade e.g. vue 1 => vue 2

`npm up vue@2`


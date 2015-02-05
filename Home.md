This is a small guide for eveyone willing to create new PRs to get some 3rd party library officially integrated as a Meteor Package.


## Aims

Eventually get one single official package for each popular 3rd party library which is automatically kept up to date with the latest release.


## How

Submitting PRs directly to upstream repositories: a good strategy could be to keep PRs al lean as possible to maximize acceptance probability and eventually get the repository enabled on autopublish.meteor.com together with a working webhook!

# Step by Step Guide

1. Ask the permissions to be alble to fork a repo on [MeteorPackaging](https://github.com/MeteorPackaging)
2. fork the official 3rd party library repo on MeteorPackaging
3. clone the forked repo locally to your machine
3. identify which brach is used for development (might be `master`, `devel`, `next`, `future`, etc...): usually it is the one with more recent commits...
4. create a new `meteor-integration` branch starting from the one identifyied at point 3)
5. identify the build system in use (which is usually leveraged to keep files like `bower.json`, `composer.json`, and `component.json` up to date with new releases' version...)
6. hook into it to automatically generate the `package.js` file needed for Meteor publish
7. figure out wich files are to be added within the `package.js` file (preferring source files not being minified or uglified...)
8. test the modified build system 
9. test the package locally with a simple test app

## Users and Organizations

At the moment we need the `meteorpublish` user to be registered among the maintainers of the package to be published in order for the procedure used by autopublish.meteor.com to work.

So when starting a new integration attempt you should do the following:

1. register a new organization with a name sounding as official as possible
2. add `meteorpublish` to the organization's team
3. add also other users that might be willing to participate in keeping the package monitored and up to date (e.g., official library maintainers, other users which used to have old wrapper packages for the same library, etc.)
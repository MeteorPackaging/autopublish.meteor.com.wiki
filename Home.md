This is a quick guide for integrating 3rd party libraries "officially" as a Meteor Package.


## Aims

Eventually get one single official Meteor package for each popular 3rd party library which is automatically kept up to date with the latest release of the library.


## How

The library should be forked in the [MeteorPackaging](https://github.com/MeteorPackaging) organization, and a lean PR should be created that adds Meteor integration. Optionally, that pull request could be made against the upstream repo of the original library, in case the author wants to integrate Meteor support in its repo.

We want to eventually get the repository enabled on autopublish.meteor.com together with a working webhook!


# Step by Step Guide

1. Ask @dandv or @splendido in [this issue](https://github.com/MeteorCommunity/discussions/issues/14) for permission to fork the repo in the [MeteorPackaging](https://github.com/MeteorPackaging) org.
2. Fork the 3rd party library repo in the MeteorPackaging org.
3. Clone the forked repo locally to your machine.
4. Read CONTRIBUTING.md and identify which branch is used for development (might be `master`, `devel`, `next`, `future`, etc...). Usually it is the one with more recent commits.
5. Create a new `meteor-integration` branch starting from the one identified above: `git checkout -b meteor-integration devel`.
6. Identify the build system in use (which is usually leveraged to keep files like `bower.json`, `composer.json`, and `component.json` up to date with new releases): grunt, gulp, make etc.
7. Hook into it to automatically generate the `package.js` file needed for `meteor publish` (you can have a look at already presented PRs on [this page](https://github.com/MeteorPackaging/autopublish.meteor.com/wiki/Known-Attempts-to-get-Official-Integration) to get some quick example and possibly copy/paste some code).
8. Figure out which files to add in the `package.js` file. Don't add the minified or uglified files because Meteor already does that bundling. Look for `dist` files instead.
9. Test the modified build system making sure you get the `package.js` file in the root directory of the project.
10. Test the package locally with a simple test app.
11. Consider some known [caveats](https://github.com/MeteorPackaging/autopublish.meteor.com/wiki/Caveat).
12. `meteor publish --create` the new package to Atmosphere (there should already be a `package.js` file, created with step 9). See [Users and Organizations](#users-and-organizations) below.
13. Commit the changes to the `meteor-integration` branch (the commit message might be `Meteor Integration`): please try to do it with a **single commit** since this might help reviewers to cherry-pick it for testing!
14. Push the new branch to the *Meteor Packaging* fork.
15. Create a new pull request against the development branch in the upstream repo, asking to merge the `meteor-integration` branch from the forked repo. See [this template PR text](https://github.com/MeteorPackaging/autopublish.meteor.com/wiki/Suggested-OT-texts-for-new-PR).
16. Add a reference to the newly created PR on [this page](https://github.com/MeteorPackaging/autopublish.meteor.com/wiki/Known-Attempts-to-get-Official-Integration), taking care to update its status through time.

For more detailed instructions, see the original ["How to do this"](https://github.com/MeteorCommunity/discussions/issues/14) section in the "Official Meteor integrations" thread.


## Users and Organizations

At the moment we need the `meteorpublish` user to be registered among the maintainers of the package to be published in order for the procedure used by autopublish.meteor.com to work.

So when starting a new integration attempt you should do the following:

0. Log into your Meteor Developer account at http://meteor.com.
1. Register a new organization with a name sounding as official as possible, i.e. close to the library's name. If the name is already taken, contact @dandv to be transferred control.
2. Add `meteorpublish` to the organization's team
3. Add also other users that might be willing to participate in keeping the package monitored and up to date (e.g., official library maintainers, other users which used to have old wrapper packages for the same library, etc.)
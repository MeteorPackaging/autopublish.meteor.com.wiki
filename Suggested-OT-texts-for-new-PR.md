## Proposal 1 (first attempt)

Hello guys,

As you might know, the [Meteor](https://www.meteor.com/) community is widely using `Package Name Here`. We had many different wrapper packages all doing the same thing, so I'm submitting a PR that integrates Meteor packaging directly into your repository: at the end of this merge process, in case you'll find yourself comfortable with it, we'll get automated new meteor package releases at every new release of `Package Name Here`.

I've made this PR as lean as possible so not to pick up too much space within your repository: basically it adds only a `pacakge.js` file among the ones already present for the other PMs. This should be not too much pretending.

All you have to do after accepting this PR would be:

1. create an account at https://meteor.com/ (click SIGN IN, then Create account). After you've done that, please let me know the name of the account, and we'll add you as a maintainer of the `Organization Name Here` organization (which has been alredy reserved to make things simpler for you).

2. head to [autopublish.meteor.com](http://autopublish.meteor.com/) sign in with your gitHub account, locate this repository and enable it for autopublish by toggling the checkbox you'll find on the right side of the repository item. You can get an idea about how Meteor Autopublish works by having a quick look at [this page](http://autopublish.meteor.com/howitworks), but basically it creates a [web hook](https://help.github.com/articles/about-webhooks/) to let us know when you push new tags. And when you'll release new versions, autopublish.meteor.com will automatically take delivery for publishing the new version also for Meteor!

3. In case you're not comfortable with autopublish.meteor.com having access rights to your repos for good, please head to [GitHub Application Settings](https://github.com/settings/applications) and revoke permissions for *Meteor Autopublish*.

Please note that you will not be able to toggle your repository until you'll have the `package.js` file on your master branch.

Please also note that we've already published the current version of the package on [Atmosphere](https://atmospherejs.com/ORG-NAME/PACKAGE-NAME) (Meteor's package directory) under the name `Package Name Here`. 
But if you think another name would be a better fit, just let us know!

Thanks in advance for your availability and collaboration and congratulation for the awesome project!
`Your Name Here` & the [Meteor Packaging Team](https://github.com/orgs/MeteorPackaging/people)
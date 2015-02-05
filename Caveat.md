Here you can find some things you should take into consideration while preparing nre PRs

## Package metadata

#### name

the name cannot contain special characters but the `:` (used to separate the publisher's name, from the package's name) and the `-`.
The `.` is also allowed but...

## README.md

* Meteor parses a long-form package description from the overall project README.md, but doesn't recognize headers unless there is a space between the ocotothorpe and the section name. If we don't add a space here, meteor publish will complain that the long-form description is too long.

* in case the name for the documentation file is not `README.md` (might be `README.markdow` or cuold be inside some subfolder...) the actual name must be specified inside the `Package.describe` call with:

```
Package.describe({
  // ususal fields here...
  documentation: "README.markdown",
});
```

Here you can find some things you should take into consideration while preparing Meteor integration PRs.

## Package metadata

#### name

the name cannot contain special characters but the `:` (used to separate the publisher's name, from the package's name) and the `-`.
The `.` is also allowed but...

## README.md

* Meteor parses a long-form package description from the overall project README.md, but doesn't recognize headers unless there is a space between the ocotothorpe and the section name. If we don't add a space here, meteor publish will complain that the long-form description is too long.

* in case the name for the documentation file is not `README.md` (might be `README.markdown` or could be inside a subfolder), the actual name must be specified inside the `Package.describe` call with:

```
Package.describe({
  // usual fields here...
  documentation: "path/to/README.markdown",
});
```

## Useful RegExp

Should you ever had to automatically update the version number appearing inside some `package.js`, `bower.json`. composer.json`, etc. (this will probably happen 99% of the times...) the following regexp might turn useful:

```RegExp
/(version?\s?=?\:?\s\')([\d\.]*)\'/gi
```

for example you can configure a Grunt task to be run with [grunt-text-replace](https://www.npmjs.com/package/grunt-text-replace) like this:

```javascript
module.exports = function(grunt) {
  var _pkg = grunt.file.readJSON('package.json');

  //Project configuration.
  grunt.initConfig({
    pkg: _pkg,
    replace: {
      example: {
        src: [
          'bower.js',
          'package.js',
        ],
        overwrite: true,
        replacements: [{
          from: /(version?\s?=?\:?\s\')([\d\.]*)\'/gi,
          to: '$1' + _pkg.version + "'"
        }]
      }
    }
  });
  
  grunt.loadNpmTasks('grunt-text-replace');
  
  grunt.registerTask('sometask', ['taskone', 'tasktwo', 'replace', 'taskthree']);
};
```

supposing

```
_pck.version = 2.0.0
```

the above task should be able to perform the following replaces:

```
version =: '1.1.1'  -->  version =: '2.0.0'
version=: '1.1.1'   -->  version=: '2.0.0'
version : '1.1.1'   -->  version : '2.0.0'
version: '1.1.1'    -->  version: '2.0.0'
version = '1.1.1'   -->  version = '2.0.0'
version= '1.1.1'    -->  version= '2.0.0'
version  '1.1.1'    -->  version  '2.0.0'
version '1.1.1'     -->  version '2.0.0'
version =:'1.1.1'   -->  version =:'2.0.0'
version=:'1.1.1'    -->  version=:'2.0.0'
version :'1.1.1'    -->  version :'2.0.0'
version:'1.1.1'     -->  version:'2.0.0'
version ='1.1.1'    -->  version ='2.0.0'
version='1.1.1'     -->  version='2.0.0'
version '1.1.1'     -->  version '2.0.0'
version'1.1.1'      -->  version'2.0.0'
```
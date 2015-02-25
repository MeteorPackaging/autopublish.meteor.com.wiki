Below are some aspects you should consider while preparing Meteor integration PRs.

## Package name

The package name must be in the `<organization:package-name>` format. The organization cannot contain any special characters (except possibly `.`?). The package name can contain `-`.

## README.md

* Meteor parses a long-form package description from the overall project README.md, but doesn't recognize headers unless there is a space between the hash sign and the section name (see [meteor#3644](https://github.com/meteor/meteor/issues/3644)). If we don't add a space here, `meteorpublish` will complain that the long-form description is too long.

* If the documentation file is not `README.md` (it might be `README.markdown` or could be inside a subfolder), the actual name must be specified inside the `Package.describe` call with:

```
Package.describe({
  // usual fields here...
  documentation: "path/to/README.markdown",
});
```

## Replacing the version in package.js/bower.json etc.

Should you ever want to automatically update the version number appearing inside `package.js`, `bower.json`, `composer.json` etc. (this will probably happen 99% of the time...) the following regexp might be useful:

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

Let's say we have

```
_pck.version = 2.0.0
```

Then the above task should be able to perform the following replacements:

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
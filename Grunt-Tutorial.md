# Setting up a new repo with Grunt

This tutorial is intended to show how to incorporate the Grunt build tool with the [Node project boilerplate](https://github.com/illusivesunrae/node-project-boilerplate). This tutorial will cover:

1. [Getting started](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#getting-started)
1. [Tutorial packages](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#tutorial-packages)
1. [Installing grunt](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#installing-grunt)
1. [Adding a configuration file](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#adding-a-configuration-file)
1. [Creating a local development server](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#creating-a-local-development-server)
1. [Configuring the watch task](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#configuring-the-watch-task)
1. [Compiling and bundling code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#compiling-and-bundling-code)
1. [Minifying Code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#minifying-code)
1. [Adding a banner](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#adding-a-banner)
1. [Configuring build and default tasks](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#configuring-build-and-default-tasks)
1. [gruntfile.js end-tutorial example](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#gruntfilejs-end-tutorial-example)

Following this tutorial will help you create a repository similar to my [Grunt project boilerplate](https://github.com/illusivesunrae/grunt-project-boilerplate/).

## Getting started

Before beginning this tutorial, make sure you have installed the project repository locally, and followed the [basic setup instructions](https://github.com/illusivesunrae/node-project-boilerplate#setup).

## Tutorial packages

Below is the full list of packages we'll be using throughout this tutorial. Feel free to follow along and install them as they appear in the tutorial, or install them all at once.

- [@babel/core](https://babeljs.io/)
- [@babel/preset-env](https://babeljs.io/)
- [grunt](https://gruntjs.com/)
- [grunt-banner](https://www.npmjs.com/package/grunt-banner)
- [grunt-contrib-connect](https://github.com/gruntjs/grunt-contrib-connect)
- [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify)
- [grunt-contrib-watch](https://github.com/gruntjs/grunt-contrib-watch)
- [grunt-rollup](https://www.npmjs.com/package/grunt-rollup)
- [rollup-plugin-babel](https://www.npmjs.com/package/rollup-plugin-babel)

To install all of them at once, simply run the following command in your terminal (while inside your project folder):

```
npm install --save-dev @babel/core @babel/preset-env grunt grunt-banner grunt-contrib-connect grunt-contrib-uglify grunt-contrib-watch grunt-rollup rollup-plugin-babel
```

## Installing Grunt

Before you do anything else, you will need to install Grunt. To do this, run the following in your terminal:

```
npm install --save-dev grunt
```

## Adding a configuration file

Grunt uses a `gruntfile.js` or `gruntfile.coffee` configuration file in the project's root directory to control the settings for the various tasks it runs. You can find the basic wrapper you will need to start below:

```js
module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    
  });
};
```

## Creating a local development server

We will be using the `grunt-contrib-connect` plugin to configure our local server for this tutorial. For additional configuration options, see the [grunt-contrib-connect documentation](https://github.com/gruntjs/grunt-contrib-connect).

### Install the plugin

```
npm install --save-dev grunt-contrib-connect
```

### Enable the plugin

Next, we must enable the plugin within our `gruntfile.js`. We do this by adding the following below (and outside of) our `grunt.initConfig` function:

```js
grunt.loadNpmTasks('grunt-contrib-connect');
```

### Add the task to the configuration file

Now we will add a `connect` task with our preferred options to our configuration file. The options below are set to:

* use `http://localhost:3000`
* serve files from the `dist` folder
* trigger a live reload server upon files changing (must be triggered by another task)
* run the server indefinitely

```js
connect: {
      server: {
        options: {
          port: 3000,
          base: 'dist',
          livereload: true,
          keepalive: true
        }
      }
},
```

## Configuring the watch task

In order to trigger the livereload, the `grunt-contrib-connect` plugin must be paired with another plugin, such as the `grunt-contrib-watch` plugin. The `connect` task will inject a live reload script tag into your page, and the `watch` task will trigger the reload script when files are changed.

### Install the plugin

```
npm install --save-dev grunt-contrib-watch
```

### Enable the plugin

Again, we must enable the plugin within our `Gruntfile.js`.

```js
grunt.loadNpmTasks('grunt-contrib-watch');
```

### Add the task to the configuration file

Finally, we will add the `watch` task below our `connect` task.

```js
watch: {
      options: {
        atBegin: true
      },
      files: ['src/**', 'dist/index.html'],
      tasks: [ 'connect' ]
},
```

## Compiling and bundling code

There are many approaches to compiling and bundling code with Grunt. For the purposes of this tutorial, we will be using `rollup.js` to bundle our code and `Babel` to compile it. We will be using the `Babel` plugin for `rollup.js`.

### Install the plugins and dependencies

```
npm install --save-dev grunt-rollup rollup-plugin-babel @babel/core @babel/preset-env
```

### Load the plugins

The `rollup.js` plugin loads the same as the previous to plugins:

```js
grunt.loadNpmTasks('grunt-rollup');
```

Because the `Babel` plugin will be used within the configuration of the `rollup.js` plugin, we will need to `require` it above the `grunt.initConfig()` function as seen below:

```js
var babel = require('rollup-plugin-babel');
```

### Configure the rollup.js task

Below our `watch` task, we will add a new `rollup` task:

```js
rollup: {
      options: {
        plugins: [
          babel()
        ],
        format: 'iife',
        name: 'Component'
      },
      files: {
        'dest': 'dist/main.js',
        'src': 'src/index.js'
      }
},
```

Here we are able to establish which files should be bundled, where they should be output to, what format they should be output as, and what namespace it should use.

### Configure Babel

To configure `Babel` we will need to add a `.babelrc` file to our project. This will establish the standards we want `Babel` to use:

```jsonc
{
  "presets": [
      [
          "@babel/preset-env"
      ]
  ]
}
```

Next, within our `rollup` task, we will add an option to use runtime helpers and explicitly exclude our node_modules folder.

```js
rollup: {
      options: {
        plugins: [
          babel({
            exclude: './node_modules/**',
            runtimeHelpers: true
          })
        ],
        format: 'iife',
        name: 'Component'
      },
      files: {
        'dest': 'dist/main.js',
        'src': 'src/index.js'
      }
},
```

### Add rollup to our watch task

Now we will update our `watch` task to run our `rollup` task when it is executed.

```js
watch: {
      options: {
        atBegin: true
      },
      files: ['src/**', 'dist/index.html'],
      tasks: [ 'rollup', 'connect' ]
},
```

## Minifying Code

To minify our JavaScript bundle, we will use `uglify.js`.

### Install the plugin

```
npm install --save-dev grunt-contrib-uglify
```

### Load the plugin

```js
grunt.loadNpmTasks('grunt-contrib-uglify');
```

### Configure uglify

In order to set up `uglify`, all we need to do is specify a source, and a destination. We have set up the example configuration below to use a specific `target` (in this case `dist`). `Targets` can be named anything (outside special keywords) and allow users to create multiple, separate tasks for a given task.

```js
uglify: {
      dist: {
        src: 'dist/main.js',
        dest: 'dist/main.min.js'
      }
},
```

## Adding a banner

Banners are used to add information (such as version number, package name, license, etc.) to the top of file. Here we will be adding a banner to the top of our bundle and minified JS files.

### Install the plugin

```
npm install --save-dev grunt-banner
```

### Load the plugin

```js
grunt.loadNpmTasks('grunt-banner');
```

### Create the banner template

We will use `grunt-banner` to add our banner to our bundled JS file; however, comments such as our banner are removed when a file is minified. We will add a new `option` to our `uglify` task to add the banner to our minified file. To prevent duplication, we will create a banner template for both tasks to reference.

We will want to pull data from our `package.json` file, so we will add a means of doing so. Then, we will create our banner reference. We will place these just inside our `grunt.initConfig()` function as show below.

```js
pkg: grunt.file.readJSON('package.json'),
    banner: `/*! 
  * <%= pkg.name %> - @version <%= pkg.version %>

  * Copyright (C) 2018 The Trustees of Indiana University
  * SPDX-License-Identifier: BSD-3-Clause
*/\n`,
```

### Configure the usebanner task

Like the `uglify` task, we will use `dist` as our `target`. We will then add options that determine where the banner should appear in the file, what to use for the banner, whether or not there should be a line break after the banner, and what files should receive the banner.

```js
usebanner: {
      dist: {
        options: {
          position: 'top',
          banner: `<%= banner %>`,
          linebreak: true
        },
        files: {
          src: [ 'dist/main.js' ]
        }
      }
}
```

### Add usebanner to our watch task

Because the `usebanner` task is intended to be used on our bundled JS file, we will go ahead and add it to our `watch` task. The `rollup` task bundles the `src/index.js` file as `dist/main.js`. The `usebanner:dist` task adds the banner to the `dist/main.js` file. Therefore, the `rollup` task must be run before the `usebanner:dist` task, otherwise the `dist/main.js` file will not exist, or may be overwritten without the banner.

```js
watch: {
      options: {
        atBegin: true
      },
      files: ['src/**', 'dist/index.html'],
      tasks: [ 'rollup', 'usebanner:dist', 'connect' ]
},
```

### Add the banner to the uglify task

We will now update the `uglify` task to use the banner template we created.

```js
uglify: {
      options: {
        banner: `<%= banner %>`
      },
      dist: {
        src: 'dist/main.js',
        dest: 'dist/main.min.js'
      }
},
```

## Configuring build and default tasks

We are not currently referencing our `uglify` task anywhere. Minification is primarily performed for production-level code. As a result, we really only need to output this once our code is ready to be built. We can create a new `task` to control our `build` process. Below (and outside of) our `grunt.initConfig()` function, we can register our new `build` task:

```
grunt.registerTask('build', ['rollup', 'uglify:dist', 'usebanner:dist']);
```

We have set up a `watch` task that can be used to run our server for local development, bundle our JS, and add the appropriate banner. Since this will be the task we use most often, we can set this as the `default` task, using a similar method.

```js
grunt.registerTask('default', ['watch']);
```

### Add scripts to package.json

We can now alias these tasks as `npm` scripts within our `package.json` file.

```JSON
"scripts": {
    "start": "grunt",
    "build": "grunt build"
  },
```

Now we can run `npm run start` to setup our local development server and watch our files, and use `npm run build` to build out our production-ready bundle.

***

## gruntfile.js end-tutorial example

Here's what our `gruntfile.js` looks like at the end of the tutorial:

```js
module.exports = function(grunt) {
  var babel = require('rollup-plugin-babel');

  // Project configuration.
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    banner: `/*! 
  * <%= pkg.name %> - @version <%= pkg.version %>

  * Copyright (C) 2018 The Trustees of Indiana University
  * SPDX-License-Identifier: BSD-3-Clause
*/\n`,
    connect: {
      server: {
        options: {
          port: 3000,
          base: 'dist',
          livereload: true,
          keepalive: true
        }
      }
    },
    watch: {
      options: {
        atBegin: true
      },
      files: ['src/**', 'dist/index.html'],
      tasks: [ 'rollup', 'usebanner:dist', 'connect' ]
    },
    rollup: {
      options: {
        plugins: [
          babel({
            exclude: './node_modules/**',
            runtimeHelpers: true
          })
        ],
        format: 'iife',
        name: 'Component'
      },
      files: {
        'dest': 'dist/main.js',
        'src': 'src/index.js'
      }
    },
    uglify: {
      options: {
        banner: `<%= banner %>`
      },
      dist: {
        src: 'dist/main.js',
        dest: 'dist/main.min.js'
      }
    },
    usebanner: {
      dist: {
        options: {
          position: 'top',
          banner: `<%= banner %>`,
          linebreak: true
        },
        files: {
          src: [ 'dist/main.js' ]
        }
      }
    }
  });

  // Load the plugins.
  grunt.loadNpmTasks('grunt-banner');
  grunt.loadNpmTasks('grunt-contrib-connect');
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-watch');
  grunt.loadNpmTasks('grunt-rollup');

  // Default task(s).
  grunt.registerTask('default', ['watch']);

  grunt.registerTask('build', ['rollup', 'uglify:dist', 'usebanner:dist']);

};
```
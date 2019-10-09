# Setting up a new repo with Grunt

This tutorial is intended to show how to incorporate the Grunt build tool with the [Node project boilerplate](https://github.com/illusivesunrae/node-project-boilerplate). This tutorial will cover:

1. [Installing grunt](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#installing-grunt)
1. [Adding a configuration file](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#adding-a-configuration-file)
1. [Creating a local development server](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#creating-a-local-development-server)
1. [Configuring the watch task](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#configuring-the-watch-task)
1. [Compiling and bundling code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Grunt-Tutorial#compiling-and-bundling-code)
1. Minifying Code
1. Adding a banner
1. Setting up Sass

Following this tutorial will help you create a repository similar to my [Grunt project boilerplate](https://github.com/illusivesunrae/grunt-project-boilerplate/).

## Installing Grunt

Before you do anything else, you will need to install Grunt. To do this, run the following in your terminal:

```
npm install --save-dev grunt
```

## Adding a configuration file

Grunt uses a `gruntfile.js` or `gruntfile.coffee` configuration file to control the settings for the various tasks it runs. You can find the basic wrapper you will need to start below:

```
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

Next, we must enable the plugin within our `Gruntfile.js`. We do this by adding the following below (and outside of) our `grunt.initConfig` function:

```
grunt.loadNpmTasks('grunt-contrib-connect');
```

### Add the task to the configuration file

Now we will add a `connect` task with our preferred options to our configuration file. The options below are set to:

* use `http://localhost:3000`
* serve files from the `dist` folder
* trigger a live reload server upon files changing (must be triggered by another task)
* run the server indefinitely

```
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

```
grunt.loadNpmTasks('grunt-contrib-connect');
```

### Add the task to the configuration file

Finally, we will add the `watch` task below our `connect` task.

```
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

```
grunt.loadNpmTasks('grunt-rollup');
```

Because the `Babel` plugin will be used within the configuration of the `rollup.js` plugin, we will need to `require` it above the `grunt.initConfig()` function as seen below:

```
var babel = require('rollup-plugin-babel');
```

### Configure the rollup.js task

Below our `watch` task, we will add a new `rollup` task:

```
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

### Configuring Babel

To configure `Babel` we will need to add a `.babelrc` file to our project. This will establish the standards we want `Babel` to use:

```
{
  "presets": [
      [
          "@babel/preset-env"
      ]
  ]
}
```

Next, within our `rollup` task, we will add an option to use runtime helpers and explicitly exclude our node_modules folder.

```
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

```
watch: {
      options: {
        atBegin: true
      },
      files: ['src/**', 'dist/index.html'],
      tasks: [ 'rollup', 'connect' ]
},
```
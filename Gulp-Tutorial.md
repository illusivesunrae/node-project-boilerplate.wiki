# Setting up a new repo with Gulp

This tutorial is intended to show how to incorporate the Gulp build tool with the [Node project boilerplate](https://github.com/illusivesunrae/node-project-boilerplate). This tutorial will cover:

1. [Getting started](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#getting-started)
1. [Tutorial packages](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#tutorial-packages)
1. [Installing Gulp](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#installing-gulp)
1. [Adding the gulpfile.js](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#adding-the-gulpjs-file)
1. [Creating a local development server](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#creating-a-local-development-server)
1. [Compiling and bundling code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#compiling-and-bundling-code)
1. [Minifying Code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#minifying-code)
1. [Adding a banner](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#adding-a-banner)
1. [Configuring build and default tasks](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#configuring-build-and-default-tasks)
1. [gulpfile.js end-tutorial example](https://github.com/illusivesunrae/node-project-boilerplate/wiki/Gulp-Tutorial#gulpfilejs-end-tutorial-example)

Following this tutorial will help you create a repository similar to my [Gulp project boilerplate](https://github.com/illusivesunrae/gulp-project-boilerplate/).

## Getting started

Before beginning this tutorial, make sure you have installed the project repository locally, and followed the [basic setup instructions](https://github.com/illusivesunrae/node-project-boilerplate#setup).

## Tutorial packages

Below is the full list of packages we'll be using throughout this tutorial. Feel free to follow along and install them as they appear in the tutorial, or install them all at once.

- [@babel/core](https://babeljs.io/)
- [@babel/preset-env](https://babeljs.io/)
- [browser-sync](https://www.browsersync.io/docs/gulp)
- [gulp](https://gulpjs.com/docs/en/getting-started/quick-start)
- [gulp-header](https://www.npmjs.com/package/gulp-header)
- [gulp-rename](https://www.npmjs.com/package/gulp-rename)
- [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
- [rollup](https://rollupjs.org/guide/en/#gulp)
- [rollup-plugin-babel](https://www.npmjs.com/package/rollup-plugin-babel)

To install all of them at once, simply run the following command in your terminal (while inside your project folder):

```
npm install --save-dev @babel/core @babel/preset-env browser-sync gulp gulp-header gulp-rename gulp-uglify rollup rollup-plugin-babel
```

## Installing Gulp

Before you do anything else, you will need to install Gulp. To do this, run the following in your terminal:

```
npm install --save-dev gulp
```

## Adding the gulp.js file

Gulp uses a `gulpfile.js` file in the project's root directory that automatically loads when you run the `gulp` command (though it does also allow the use of languages that require transpilation such as `gulpfile.ts` or `gulpfile.babel.js`). Unlike other build tools, Gulp does not use a configuration file, but is instead written in plain JS. You will need to `require` the tools and plugins you wish to use and export any functions you wish to call from the command line. We will start by requiring the tasks we want to use from Gulp.

```js
const { dest, series, src, watch } = require('gulp');
```

I typically add my `require` statements alphabetically in the following order:

1. Destructured module imports
1. Generic module imports
1. Local imports

## Creating a local development server

We will be using the `browser-sync` API to create our local server for this tutorial. For additional configuration options, see the [Browsersync documentation](https://www.browsersync.io/docs/gulp).

### Install the package

```
npm install --save-dev browser-sync
```

### Import the module

Next, we must require `browser-sync` within our `gulpfile.js`. We do this by adding the following below our Gulp `require` statement:

```js
const browserSync = require('browser-sync').create();
```

### Add server functions

Now we will write a function to create a local server with `browser-sync`, and a separate function to reload the server. The options below are set to:

* serve files from the `dist` folder
* trigger the server to reload upon `.html` files changing (must be triggered by another function)

```js
function reload(done) {
  browserSync.reload();
  done();
}

function server() {
  browserSync.init({
    server: {
      baseDir: './dist'
    }
  });
  watch('dist/*.html', reload);
}
```

As you can see, we use the built-in Gulp `watch` task to control our reload. When the watcher notices changes to any files ending in `.html` within the `dist` folder, it triggers the `reload` task. Any tasks triggered in this way must signal task completion, or they will only ever run once.

## Compiling and bundling code

There are many approaches to compiling and bundling code with Gulp. For the purposes of this tutorial, we will be using `rollup.js` to bundle our code and `Babel` to compile it. We will be using the `Babel` plugin for `rollup.js`.

### Install the API and plugin

```
npm install --save-dev rollup rollup-plugin-babel @babel/core @babel/preset-env
```

### Import the modules

The `rollup.js` API `Babel` plugin are imported the same as the previous modules:

```js
const babel = require('rollup-plugin-babel');
const rollup = require('rollup');
```

### Add bundling function

Below our `server` function, we will add a new `bundleJS` function:

```js
function bundleJS() {
  return rollup.rollup({
    input: './src/index.js',
    plugins: [babel({ runtimeHelpers: true })]
  }).then(bundle => {
    return bundle.write({
      file: './dist/main.js',
      format: 'iife',
      name: 'Component'
    });
  });
}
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

### Add a `watch` task for our JS

Now we will update our `server` function to trigger our `bundleJS` task when changes are made to `.js` files in our `src` folder.

```js
function server() {
  browserSync.init({
    server: {
      baseDir: './dist'
    }
  });
  watch('src/**.js', { ignoreInitial: false }, bundleJS);
  watch('dist/*.html', reload);
}
```

As you can see, I have added the `ignoreInitial: false` option to execute the `bundleJS` task before a reload is triggered. We add this for the `bundleJS` task because changes may have been made to the `dist/index.js` file that have not been compiled to the `dist/main.js` file yet, whereas all changes to the `index.html` file are within one file.

## Minifying Code

To minify our JavaScript bundle, we will use the `uglify.js` plugin for Gulp. Unlike the `uglify.js` plugins for other build tools, the `gulp-uglify` package does not include a method for outputting the minified file with a new file extension (such as `.min.js`). For this reason, we will also be using the `gulp-rename` plugin to create the desired file extension.

### Install the plugins

```
npm install --save-dev gulp-uglify gulp-rename
```

### Import the plugins

```js
const rename = require('gulp-rename');
const uglify = require('gulp-uglify');
```

### Add minification function

We will write a function called `minifyJS` specifying which files we want to minify, the suffix to add to our filename, and the desired destination.

```js
function minifyJS() {
  return src('./dist/main.js')
    .pipe(uglify())
    .pipe(rename({ suffix: '.min' }))
    .pipe(dest('./dist'));
}
```

## Adding a banner

Banners are used to add information (such as version number, package name, license, etc.) to the top of file. Here we will be adding a banner to the top of our bundled and minified JS files.

### Install the extension

```
npm install --save-dev gulp-header
```

### Import the module

We will want to pull data from our `package.json` file. To do so, we will import it as well.

```js
const banner = require('gulp-header');
const pkg = require('./package.json');
```

### Create the banner template

Before we configure our banner function, we will create a template that pulls the package name and version from our `package.json` file.

```js
const bannerTemplate = [`/*! 
* ${pkg.name} - @version ${pkg.version}

* Copyright (C) 2018 The Trustees of Indiana University
* SPDX-License-Identifier: BSD-3-Clause
*/\n`];
```

### Add banner function

Within our `bannerJS` function we will select all the `.js` files within our `dist` folder, add the banner template that we created, and output them back to `dist` folder after.

```js
function bannerJS() {
  return src('./dist/*.js')
    .pipe(banner(bannerTemplate, { pkg: pkg }))
    .pipe(dest('./dist/'))
}
```

## Configuring build and default tasks

We are not currently referencing our `minifyJS` or `bannerJS` functions anywhere. We really only need to run these on production-ready code. We can create a new `task` to control our `build` process. Below the rest of our code, we can `export` a new `build` task.

```js
exports.build = series(bundleJS, minifyJS, bannerJS);
```
We use the Gulp `series` task to run our `bundleJS`, `minifyJS`, and `bannerJS` functions in order. We want to run our functions in this order to ensure that our code is properly bundled, minified, and then our banner is added to both our minified and non-minified `.js` files.

We also want to create a `default` `export` to control trigger our `server` function.

```js
exports.default = server;
```

### Add scripts to package.json

We can now alias these tasks as `npm` scripts within our `package.json` file.

```JSON
"scripts": {
    "start": "gulp",
    "build": "gulp build"
  },
```

Now we can run `npm run start` to setup our local development server and watch our files, and use `npm run build` to build out our production-ready bundle.

***

## gulpfile.js end-tutorial example

Here's what our `gulpfile.js` looks like at the end of the tutorial:

```js
const { dest, series, src, watch } = require('gulp');
const babel = require('rollup-plugin-babel');
const banner = require('gulp-header');
const browserSync = require('browser-sync').create();
const rename = require('gulp-rename');
const rollup = require('rollup');
const uglify = require('gulp-uglify');
const pkg = require('./package.json');

const bannerTemplate = [`/*! 
* ${pkg.name} - @version ${pkg.version}

* Copyright (C) 2018 The Trustees of Indiana University
* SPDX-License-Identifier: BSD-3-Clause
*/\n`];

function reload(done) {
  browserSync.reload();
  done();
}

function server() {
  browserSync.init({
    server: {
      baseDir: './dist'
    }
  });
  watch('src/**.js', { ignoreInitial: false }, bundleJS);
  watch('dist/*.html', reload);
}

function bundleJS() {
  return rollup.rollup({
    input: './src/index.js',
    plugins: [babel({ runtimeHelpers: true })]
  }).then(bundle => {
    return bundle.write({
      file: './dist/main.js',
      format: 'iife',
      name: 'Component'
    });
  });
}

function bannerJS() {
  return src('./dist/*.js')
    .pipe(banner(bannerTemplate, { pkg: pkg }))
    .pipe(dest('./dist/'))
}

function minifyJS() {
  return src('./dist/main.js')
    .pipe(uglify())
    .pipe(rename({ suffix: '.min' }))
    .pipe(dest('./dist'));
}

exports.build = series(bundleJS, minifyJS, bannerJS);

exports.default = server;
```
# Setting up a new repo with webpack

This tutorial is intended to show how to incorporate the webpack build tool with the [Node project boilerplate](https://github.com/illusivesunrae/node-project-boilerplate). This tutorial will cover:

1. [Getting started](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#getting-started)
1. [Tutorial packages](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#tutorial-packages)
1. [Installing webpack](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#installing-webpack)
1. [Adding a configuration file](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#adding-a-configuration-file)
1. [Bundling code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#bundling-code)
1. [Compiling code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#compiling-code)
1. [Creating a local development server](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#creating-a-local-development-server)
1. [Minifying Code](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#minifying-code)
1. [Adding a banner](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#adding-a-banner)
1. [Configuring watch and build npm scripts](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#configuring-watch-and-build-npm-scripts)
1. [webpack.config.js end-tutorial example](https://github.com/illusivesunrae/node-project-boilerplate/wiki/webpack-Tutorial#webpackconfigjs-end-tutorial-example)

Following this tutorial will help you create a repository similar to my [webpack project boilerplate](https://github.com/illusivesunrae/webpack-project-boilerplate/).

## Getting started

Before beginning this tutorial, make sure you have installed the project repository locally, and followed the [basic setup instructions](https://github.com/illusivesunrae/node-project-boilerplate#setup).

## Tutorial packages

Below is the full list of packages we'll be using throughout this tutorial. Feel free to follow along and install them as they appear in the tutorial, or install them all at once.

- [@babel/core](https://babeljs.io/)
- [@babel/preset-env](https://babeljs.io/)
- [babel-loader](https://github.com/babel/babel-loader)
- [webpack](https://webpack.js.org/guides/installation/)
- [webpack-cli](https://webpack.js.org/guides/installation/)
- [webpack-dev-server](https://github.com/webpack/webpack-dev-server)

To install all of them at once, simply run the following command in your terminal (while inside your project folder):

```
npm install --save-dev @babel/core @babel/preset-env babel-loader webpack webpack-cli webpack-dev-server
```

## Installing webpack

Before you do anything else, you will need to install webpack. To do this, run the following in your terminal:

```
npm install --save-dev webpack webpack-cli
```

## Adding a configuration file

Webpack uses a `webpack.config.js` configuration file in the project's root directory to control the options used for bundling your project. You can find the basic wrapper you will need to start below:

```js
const path = require('path');

module.exports = {
  
};
```

## Bundling code

Webpack's primary purpose is to bundle code. In order to accomplish this, you will need to tell it where to find your code, and what to do with it. We will update the `module.exports` in our `webpack.config.js` file to the following:

```js
module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist'),
    libraryTarget: 'var',
    library: 'Component'
  }
};
```

The `entry` tells `webpack` where our code is located. The `output` tells `webpack` where the bundle should go, what it should be called, and how it should be namespaced.

## Compiling code

When `webpack` bundles our code, we would also like it to compile our code to a syntax that is compatible with browsers. To do this, we need to use the `Babel` loader for `webpack`.

### Install loader and dependencies

```
npm install --save-dev babel-loader @babel/core @babel/preset-env 
```

### Configure Babel

To configure `Babel` we will need to add a .babelrc file to our project. This will establish the standards we want `Babel` to use:

```jsonc
{
  "presets": [
      [
          "@babel/preset-env"
      ]
  ]
}
```

### Configure loader settings

Now we must add `babel-loader` to our `module` configuration. We will add this directly after our `output` configuration.

```js
module: {
    rules: [
      {
        test: /\.m?js$/,
        exclude: /(node_modules)/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      }
    ]
},
```

This tells `webpack` that we want to use `babel-loader` on file with the `.js` extension, as long as they aren't within the `node_modules` folder.

## Creating a local development server

### Install the module

```
npm install --save-dev webpack-dev-server
```

### Configure the devServer

We will add this directly after our `output` configuration.

```js
devServer: {
    contentBase: path.join(__dirname, 'dist'),
    index: 'index.html'
},
```

This tells `webpack` that we want to create a devServer which will serve our files from the `dist` directory.

## Minifying Code

Unlike other `build` tools, `webpack` automatically minifies the output bundle when the environment is set to `production`.

## Adding a banner

Banners are used to add information (such as version number, package name, license, etc.) to the top of file. Here we will be adding a banner to the top of our bundle.

### Including the banner plugin

The plugin that controls banners is already part of `webpack`, so there is no additional package to install; however, we will need to `require` `webpack` in our `webpack.config.js` file. 

Before we configure our banner plugin, we will create a template that pulls the package name and version from our `package.json` file. 

We will add these to the top of our file below `path`.

```js
const webpack = require('webpack');
const pkg = require('./package.json');
const banner = pkg.name + ` - @version ` + pkg.version + `

Copyright (C) 2018 The Trustees of Indiana University
SPDX-License-Identifier: BSD-3-Clause`;
```

### Configure the banner plugin

We will add this directly after our `module` configuration.

```js
plugins: [
    new webpack.BannerPlugin(banner)
]
```

## Configuring watch and build npm scripts

Currently, in order to use our `devServer` and build our package, we would need to manually run `webpack` scripts in the command line. We can now alias these tasks as `npm` scripts within our `package.json` file.

```JSON
"scripts": {
    "start": "webpack --mode development && webpack-dev-server --mode development --host 0.0.0.0 --hot --open",
    "build": "webpack --mode production"
  },
```

Now we can run `npm run start` to setup our local development server and watch our files, and use `npm run build` to build out our production-ready bundle.

***

## webpack.config.js end-tutorial example

Here's what our `webpack.config.js` looks like at the end of the tutorial:

```js
const path = require('path');
const webpack = require('webpack');
const pkg = require('./package.json');
const banner = pkg.name + ` - @version ` + pkg.version + `

Copyright (C) 2018 The Trustees of Indiana University
SPDX-License-Identifier: BSD-3-Clause`;

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist'),
    libraryTarget: 'var',
    library: 'Component'
  },
  devServer: {
    contentBase: path.join(__dirname, 'dist'),
    index: 'index.html'
  },
  module: {
    rules: [
      {
        test: /\.m?js$/,
        exclude: /(node_modules)/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      }
    ]
  },
  plugins: [
    new webpack.BannerPlugin(banner)
  ]
};
```
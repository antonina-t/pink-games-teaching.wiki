Hello! This is the setup guide for our project. We will be going through it on the first day of the camp.

## Install required programs

Make sure you have Visual Studio Code, or install it from [here](https://code.visualstudio.com).

Open VS Code, go to Extensions and install “Prettier” - this is to format our code. You can also go to the settings in VS Code and enable "Format on save".

Make sure you have `npm`: open the terminal and run
```sh
npm -version
```
If it doesn’t print a version number, install `npm` from [here](https://www.npmjs.com/get-npm).

Create a GitHub account (or use an existing one) [here](https://github.com/).

Check if you have `git`. On Windows, make sure you have Git Bash, or install it from [here](https://git-scm.com/download/win). On Mac, run `git  --version` in terminal. If it doesn’t print a version number, follow the installation instructions [here](https://git-scm.com/download/mac).

## Create the project

Choose a directory where you want to place your project. On Windows, open Git Bash in the directory. On Mac, open your terminal and navigate to the directory. Now run:
```sh
mkdir my-games
cd my-games
npm init -y 
``` 
This will create your project deirectory called `my-games`, go into that directory and initialize `npm` in it.

Open VS Code, click File -> Open Folder and choose `my-games` you just created. You should see a file called `package.json` which describes our project. Every time we install something into our project using `npm` this file will change and the dependencies will be installed into the folder `node_modules`. Take a look at `package.json` after every time we run `npm install`. Now open a terminal i VS Code, you can close Git Bash or your Mac terminal.

Let’s install `React.js` into our project (run this in VS Code terminal):  
```sh
npm install react react-dom
```

Now let us install our development dependencies (things needed to build the code that will be used in production).
When programming in React we will use a syntax called `JSX`, which lets us mix `HTML` code with `JavaScript` code. `JSX` needs to be transpiled (translated) to regular `JavaScript` for browsers to understand it. In order to do that we need a tool called `Babel`. Another thing `Babel` is great at is transpiling modern `JavaScript` to older versions, so that older browsers understand it. Let’s install `Babel`:
```sh
npm install --save-dev @babel/core @babel/preset-env @babel/preset-react
```

Now we also need to add a Babel configuration to our `package.json`:
```js
"babel": {
    "presets": [
      "@babel/preset-env",
      "@babel/preset-react"
    ]
  },
```

Next, we will install a tool called `Webpack`. `Webpack` will use `Babel` and will transpile, optimize and bundle (collect) our code for production. We will create lots of different `JavaScript` files (one for each component), `CSS` files and more, and `Webpack` will bundle it all for the web. We will end up with one `HTML` and one `JavaScript` file. Another cool feature of `Webpack` is its development server. We can start it, and every time we make a change in the code, it will automatically reload -- very practical during development. Not let’s install it all:
```sh
npm install --save-dev webpack webpack-cli webpack-dev-server babel-loader css-loader style-loader file-loader html-webpack-plugin
```

Now let’s create some structure for our code. Next to `package.json` (in the root of our project), create a folder `src` for our source code.
Inside the `src` folder, create `index.html` (the `HTML` template for `Webpack`):
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, shrink-to-fit=no"
    />
  </head>
  <body>
    <div id="app"></div>
  </body>
</html>
```

Next, add a file `index.js` (the entry point of our web application):
```js
import React from "react";
import ReactDOM from "react-dom";
import App from "./App";

ReactDOM.render(<App />, document.getElementById("app"));
```

And now, add a file `App.js` (our root React component):
```js
import React from "react";

function App() {
  return <div>Hello, world!</div>;
}

export default App;
```

Now let’s configure `Webpack`, so that it creates a distribution out of our source code. In the root of your project, create `webpack.config.js`:
```js
var path = require("path");
var HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  entry: "./src/index.js",
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "main.js",
  },
  module: {
    rules: [
      { test: /\.(js)$/, use: "babel-loader" },
      { test: /\.css$/, use: ["style-loader", "css-loader"] },
      { test: /\.(png|svg|jpg|gif)$/, use: ["file-loader"] },
    ],
  },
  mode: "development",
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/index.html",
      title: "Awesome games",
    }),
  ],
  devServer: {
    contentBase: "./dist",
  },
};
```
This file contains a configuration object for `Webpack`. We tell `Webpack` that our entry point is `index.js` and that we want the distribution code to end up in the `dist` folder. The bundled `JavaScript` file’s name will be `main.js`. All the `.js` files should be processed with `babel-loader`, all `.css` with `style-loader` and `css-loader`, all the images will be processed with `file-loader`. We set `mode` as `development`, which for production can be overridden. We use `HtmlWebpackPlugin` to create `index.html` in the `dist` folder using our own `index.html` as a template. We tell the `Webpack` development server where the code is that it should serve.

Now, how do we use `Wepback`? Let’s go to `package.json` and change the scripts object to look like so:
```js
"scripts": {
    "build": "webpack",
    "start": "webpack-dev-server --open",
    "predeploy": "webpack --mode=production"
  }
```
This enables us to run `npm run build`, `npm run start` or `npm run predeploy` in the terminal.
Let’s start with 
```sh
npm run build
```
and check that `Webpack` creates a dist folder with two files: `index.html` and `main.js`.

Now let's run 
```sh
npm start
```
which is a shorthand for `npm run start`. Your browser should open with a page saying “Hello, world!” at `localhost:8080`. This is our `App` component that has been rendered.
Try changing “Hello, world” in `App.js` to something else and see how it’s automatically switched in the browser when you save the file. To stop the dev server, press `Ctrl + C` in the terminal.

## Create our first git commit

Great, now we’ve finished the initial setup. Let’s save our work using `git`. In your terminal run
```sh
git init
```
Then, let’s create a `.gitignore` file in the root of the project and tell `git` what’s not to be included in our commits:
```sh
node_modules
```
Now run
```sh
git status
```
to check which files git is tracking. The result should be:
```
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        .gitignore
        package-lock.json
        package.json
        src/
        dist/
        webpack.config.js

nothing added to commit but untracked files present (use "git add" to track)
```

Run the following commands to create our first commit:
```sh
git add --all
git commit -m “Initial commit”
```

Now that we have a local commit (that only exists on our computer), we want to push it to our GitHub repository. Go to [https://github.com](https://github.com) and create a new repository. Then run the lines for “…or push an existing repository from the command line” in your terminal. I got these (make sure to run you own):
```sh
git remote add origin https://github.com/antonina-t/pink-games-teaching.git
git push -u origin master
```

## Publish to GitHub Pages

As the last step, let’s publish our application to GitHub Pages, so that our friends can play with it. For that, we need to create a new branch that will contain what’s in the `dist` directory. This can be easily done using the `git subtree split` command. Let’s create a new script in `package.json`, called `deploy`:
```js
"scripts": {
    "build": "webpack",
    "start": "webpack-dev-server --open",
    "predeploy": "webpack --mode=production",
    "deploy": "git subtree split --branch gh-pages --prefix dist/ && git push origin gh-pages"
  }
```

So now, in order to deploy we need to run:
```sh
npm run predeploy
git add --all
git commit -m “Some message describing our changes”
git push
npm run deploy
```

If you now go to the settings of your repository on GitHub and scroll down to GitHub Pages, you should see “Your site is published at ...”. Save that URL as a bookmark in your browser (and maybe share it with you friends!).

Phew, I think we’re done with the setup! 👍 
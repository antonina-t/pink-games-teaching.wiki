It is now time to create the core of our site.  

Let's import React Bootstrap to use as our front-end framework. This is just what the name suggests - Bootstrap (the most popular front-end framework), rebuilt for React. It will make it easy for us to create a responsive navigation bar, add buttons, modals (popups) etc., which we can find in the component library. Check it out [here](https://react-bootstrap.github.io/).

To install React Bootstrap, run:
```sh
npm install react-bootstrap bootstrap
```

Go to your `index.html` and add this to the `<head>` element:
```html
<link
  rel="stylesheet"
  href="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css"
  integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk"
  crossorigin="anonymous"
/>
```

Now we can use React Bootstrap components! Let's create a responsive navigation bar.  

But first, let's create some structure. Create a `components` folder inside our `src` folder. We can move our `App.js` there since it is our root component. Go to `index.js` and change the import of `App` to
```js
import App from "./components/App";
``` 
In the `components` folder create `Navigation.js`. Most of the code is taken from [React Bootstrap example for a mobile-friendly NavBar](https://react-bootstrap.github.io/components/navbar/#navbars-mobile-friendly)
```js
import React from "react";
import Navbar from "react-bootstrap/Navbar";
import Nav from "react-bootstrap/Nav";

function Navigation() {
  return (
    <Navbar collapseOnSelect expand="sm" bg="light" variant="light">
      <Navbar.Brand href="/">Games</Navbar.Brand>
      <Navbar.Toggle aria-controls="responsive-navbar-nav" />
      <Navbar.Collapse id="responsive-navbar-nav">
        <Nav className="mr-auto">
          <Nav.Link href="/memory">Memory</Nav.Link>
          <Nav.Link href="/snake">Snake</Nav.Link>
          <Nav.Link href="/minesweeper">Minesweeper</Nav.Link>
        </Nav>
      </Navbar.Collapse>
    </Navbar>
  );
}

export default Navigation;
```

Now let's use this new component in `App.js`:
```js
import React from "react";
import Navigation from "./Navigation";

function App() {
  return <Navigation></Navigation>;
}

export default App;
```

If you run the project, you should see our new Navbar. Clicking the links won't work yet, but don't worry, here comes React Router to the rescue!
```sh
npm install react-router react-router-dom
```
React Router lets us create a single page application with routing. Clicking the navigation links will change the URL and display different components on the page without a page reload. The browser history will also work - pressing back or forward buttons in your browser will switch the URLs and views accordingly, all without reloading the page. [Here](https://reactrouter.com/web/example/basic) is a basic example of its usage.

First, we need four new components: `Home.js` and the components for our three games. Create `Home.js` in the `components` folder, but for the games let's create some structure. Create three folders under `components`: `memory`, `snake` and `minesweeper` and place an `index.js` in each of them. Contents of `Home.js`:
```js
import React from "react";

function Home() {
  return (
    <div>
      <h2>Welcome to nostalgic games with React.js!</h2>
    </div>
  );
}

export default Home;
```
The contents of the other three should be the same for now, just change the `<h2>` content to something like "Memory/Snake/Minesweeper game will be here...".

Now to the `App.js` and change its contents to the following. All our contents need to be wrapped in a `Router` element, which is either `BrowserRouter` or `HashRouter`. We will use the latter. Underneath the Navigation component we place a `Switch` - it renders the specified element depending on the route.
```js
import React from "react";
import Navigation from "./Navigation";
import { HashRouter as Router, Switch, Route } from "react-router-dom";
import Home from "./Home";
import Memory from "./memory";
import Snake from "./snake";
import Minesweeper from "./minesweeper";

function App() {
  return (
    <Router>
      <Navigation></Navigation>
      <Switch>
        <Route exact path="/" component={Home} />
        <Route path="/memory" component={Memory} />
        <Route path="/snake" component={Snake} />
        <Route path="/minesweeper" component={Minesweeper} />
      </Switch>
    </Router>
  );
}

export default App;
```
Now let's work on `Navigation.js`: we need to update our links a bit. As we are using React Bootstrap Navbar, our links are right now `Nav.Link`s. They need to be changed to `Link`s in order for the Router to work. To keep the Bootstrap look we can just add a `className` attribute to our `Link`s. Here is the updated `Navigation.js`:
```js
import React from "react";
import Navbar from "react-bootstrap/Navbar";
import Nav from "react-bootstrap/Nav";
import { Link } from "react-router-dom";

function Navigation() {
  return (
    <Navbar collapseOnSelect expand="sm" bg="light" variant="light">
      <Link to="/" className="navbar-brand">
        Games
      </Link>
      <Navbar.Toggle aria-controls="responsive-navbar-nav" />
      <Navbar.Collapse id="responsive-navbar-nav">
        <Nav className="mr-auto">
          <Link to="/memory" className="nav-link">
            Memory
          </Link>
          <Link to="/snake" className="nav-link">
            Snake
          </Link>
          <Link to="/minesweeper" className="nav-link">
            Minesweeper
          </Link>
        </Nav>
      </Navbar.Collapse>
    </Navbar>
  );
}

export default Navigation;
```

Et voilà! Run your project and check the result. I think we need to center our text and throw in some cool background picture. For that, we need CSS.
Create `App.css` next to `App.js` with the style for our text:
```css
.text-container {
  position: absolute;
  top: 50%;
  width: 100%;
  text-align: center;
  background-color: white;
}
```
Import this file in the `App.js` by adding
```js
import "./App.css";
```
Now go to our four components (home, memory, snake and minesweeper) and add `className="text-container"` to the `<div>`s.

Create `index.css` next to the root `index.js` to add the style for the background image. You can download some image from e.g. [here](https://www.pexels.com/search/website%20background/). Create a directory `images` under `src` and save it there. Our `index.css` should look like this (change the path to the image for your image):
```css
body {
  background: url("./images/pexels-fwstudio-164005.jpg") no-repeat center center
    fixed;
  background-size: cover;
  -webkit-background-size: cover;
  -moz-background-size: cover;
  -o-background-size: cover;
}
```
Import `index.css` in your `index.js` the same way we did for the `App.js` above.

Run you code and check so that everything looks amazing.  

Now let's save our work:
```
npm run predeploy
git add --all
git commit -m "Basic webpage"
git push
npm run deploy
```

...And we're done! Great job! 🥇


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
In the `components` folder create `Navigation.js`. Most of the code is taken from [React Bootstrap examples for a mobile-friendly NavBar](https://react-bootstrap.github.io/components/navbar/#navbars-mobile-friendly)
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

Now that we have a working game where we can score our players, let us implement a leaderboard. Then we can play each other's games and leave a footprint with a cool score!

## Create a Firestore database

We are going to use Google's cloud-based database called Firestore. It is completely free up to a certain degree (max 50000 reads per day), but for our purposes it is more than enough. Just make sure you don't write a nasty `while(true)` with a database lookup in it, then the quota will fill up pretty fast ;)

To get going, open [Firebase](https://firebase.google.com/), log in with your Google account and go to console. Add a new project, call it e.g. "pink-games". You can enable Google Analytics (we won't need it, but it doesn't hurt). After the project is set up, go to Develop (menu on the left) -> Authentication -> Sign-in method and enable "Anonymous".

Now go to Develop -> Database and create a Cloud Firestore database. Choose production mode and on the next page, choose a european Firestore location (europe-west was hat I felt was closest to us).

Yay, now we have a database! Let's create a collection to store our Memory game results. Call your collection `memory` (that's Collection ID) and save a document in it. Click on Auto ID to create a random ID for the document. And add the following fields:
* `name`: string
* `timeMs`: number  

You need to provide a value for the fields. Save your own dummy score with your nickname as `name` and, say, 60000 milliseconds as a value for `timeMs`.

## Connect to the database

Now let's connect our project to this database.

Go to Project overview (button in the upper-left corner). Now click on button to add Firebase to your web app. Give it some nickname, you can choose `pink-games` again. In the snippet that you see under "Add Firebase SDK", copy only the `firebaseConfig` object. Instead of pasting all those link into our `index.html`, let's add firebase via npm (we are using [this](https://firebase.google.com/docs/web/setup#using-module-bundlers) guide):
```sh
npm install firebase
```
Now go to your root `index.js` and add this code:
```js
import * as firebase from "firebase/app";
import "firebase/analytics";
import "firebase/auth";
import "firebase/firestore";

const firebaseConfig = {
  // Paste your config object here
};

firebase.initializeApp(firebaseConfig);
firebase.analytics();
```

## Reading from the database

Now that we're connected, let's see if we can fetch that entry that we created in the `memory` collection.

First, we need to enable reads and writes to the database. Go to your Firebase console, choose Database and then Rules. Change the middle part to:
```
allow read, write: if request.auth != null;
```

And now let's try implementing reading from the database. See [documentation](https://firebase.google.com/docs/firestore/) for further studies.

First, let's try to print our leaderboard to the console. Let us create a `utils.js` file in the root of our project:
```js
import * as firebase from "firebase/app";
import "firebase/auth";
import "firebase/firestore";

export function fetchLeaderboard(game) {
  const auth = firebase.auth();
  const db = firebase.firestore();
  return auth
    .signInAnonymously()
    .then(() => db.collection(game).get())
    .then((querySnapshot) => {
      let leaderboard = [];
      querySnapshot.forEach((doc) => {
        leaderboard.push(doc.data());
      });
      return leaderboard;
    })
    .catch(function (error) {
      console.log("Error getting leaderboard: ", error);
    });
}
```

And now let us print the leaderboard to the console. Add this import to `memory/index.js`
```js
import * as firebaseUtils from "../../firebaseUtils";
```

Just temporarily, add this code to our `onCardClick`. Whenever we click a card, we will print the leaderboard to the console:
```js
utils
  .fetchLeaderboard("memory")
  .then((leaderboard) => console.log(leaderboard));
```

Notice that `fetchLeaderboard` returns a Promise and we are using `then` with a callback that executes after the leaderboard has been fetched.
In you console output you should see an array with one object: your dummy score.

You can now remove this temporary code from `onCardClick`.

## Show leaderboard in the modal

Let's incorporate our leaderboard into our modal. Here is what the modal looks like right now:
```js
import React from "react";
import Modal from "react-bootstrap/Modal";
import Button from "react-bootstrap/Button";

function ResultModal({ show, handleClose, header, body }) {
  return (
    <Modal show={show} onHide={handleClose}>
      <Modal.Header closeButton>
        <Modal.Title>{header}</Modal.Title>
      </Modal.Header>
      <Modal.Body>{body}</Modal.Body>
      <Modal.Footer>
        <Button variant="light" onClick={handleClose}>
          OK
        </Button>
      </Modal.Footer>
    </Modal>
  );
}

export default ResultModal;
```

Once the user has won the game, let us show the leaderboard in our modal.

You probably noticed that the leaderboard took a bit of time (like a second?) to load. This means that we need to let our user wait a little bit before we show it. In the meantime, we can display a spinner or just simply write "Loading leaderboard...". To get this to work we will be using `useState` and `useEffect` hooks in `ResultModal.js`. Let us import them:
```js
import { React, useState, useEffect } from "react";
```

Let us create a state variable for the leaderboard:
```
const [leaderboard, setLeaderboard] = useState(null);
```

And let's extend our `<Modal.Body>` so that it also contains the leaderboard. If we don't have any, we will show some text, otherwise we map through the leaderboard array and print out its contents in a nice way. Here is the result:
```js
<Modal show={show} onHide={handleClose}>
  <Modal.Header closeButton>
    <Modal.Title>{header}</Modal.Title>
  </Modal.Header>
  <Modal.Body>
    <p>{body}</p>
    {leaderboard ? (
      leaderboard.map((entry, i) => (
        <p key={i}>{`${i + 1}. ${entry.name}: ${entry.timeMs}ms`}</p>
      ))
    ) : (
      <p>Loading leaderboard...</p>
    )}
  </Modal.Body>
  <Modal.Footer>
    <Button variant="light" onClick={handleClose}>
      OK
    </Button>
  </Modal.Footer>
</Modal>
```

In order to fetch the leaderboard, let us use the `useEffect` hook:
```js
useEffect(() => {
  if (show) {
    console.log("Fetching leaderboard...");
    utils
      .fetchLeaderboard("memory")
      .then((fetchedLeaderboard) => setLeaderboard(fetchedLeaderboard));
  }
}, [show]);
```

Notice that the effect listens to changes to the `show` prop and fetches leaderboard every time the modal is shown.

Let us do a little refactoring: move your `prettifyTime` function to the `utils.js` file and let us use it in both `memory/index.js` and `ResultModal.js`.

## Writing to the database

We need to also add a way to save a player's score. For that purpose, let us add a text field to our modal, where the player will enter their nickname. Changes to this text field will write to a new state variable: `name`. We will also need a score to save, and it is nothing that the modal is aware of at the moment. The solution is to send a `timeMs` value as a prop from the parent component.

Define the new state variable:
```js
const [name, setName] = useState(null);
```

Define this function somewhere within the modal:
```
function saveScore() {
  if (name) {
    utils.saveScore("memory", { name: name, timeMs: timeMs });
  }
}
```

And now let us use a form control from React Bootstrap for our input field. Import it like this:
```js
import Form from "react-bootstrap/Form";
```

Insert this at the end of our `<Modal.Body>` element:
```js
<Form.Control
  type="text"
  placeholder="Your name"
  onChange={(event) => setName(event.target.value)}
/>
```

Lastly, next implement the `saveScore` in our `utils.js`:
```js
export function saveScore(game, score) {
  const auth = firebase.auth();
  const db = firebase.firestore();
  auth
    .signInAnonymously()
    .then(() => db.collection(game).add(score))
    .catch(function (error) {
      console.log("Error saving score: ", error);
    });
}
```

And we are done with the leaderboard! Save you work, and then it's time to set some records 🎮!

## Exercise

As an exercise, let us add a Leaderboard button to our StatusBar. This will allow us to see the leaderbord at any time, without having to finish the game. We will use our `ResultModal` for this purpose. But if we are summoning it from the Leaderboard button, it should not ask us to save our score. We should also pause our timer for the time that the modal is shown.

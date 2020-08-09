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


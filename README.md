# To-Do List App

This is a to-do list web app I built with Node.js, Express, EJS and MongoDB while learning back-end development. You can add tasks, check them off to delete them, and also create your own custom lists by typing a name in the URL, like `/Work` or `/School`.

The tasks are saved in MongoDB through Mongoose, so they don't disappear when the server restarts. When a list is empty, the app adds three example tasks so the page doesn't look blank. The date at the top comes from a small helper file, `date.js`.

The part I found most interesting was the custom lists. The same route handles any list name, and if the list doesn't exist yet, the app creates it. That was a nice moment when it first worked.

## How to run it

You need Node.js and MongoDB running on your computer:

```
npm install
node app.js
```

Then open http://localhost:3000. The app connects to a local database called `todolistDB`.

Fuad Tafese — github.com/fuad-tafese-dev

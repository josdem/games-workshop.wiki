# Welcome to the games-workshop wiki!

## Functionality

* [US1 Create a color](US1)
* [US2 Guess a number](US2)

## Confifguration

In your local directory: `${PROJECT_HOME}/src/main/resources/static/js` create a directory called: `config` then inside create a file called `properties.js` with this content:

```js
config = {
  url: "https://api.giphy.com/v1/gifs/search",
  key: "YOUR_KEY",
  width: 300,
  height: 150,
  sleep: 1000
}
```

In order to get a Ghipy key go here: https://developers.giphy.com/docs/api/ and click on Create App button.

Enjoy!
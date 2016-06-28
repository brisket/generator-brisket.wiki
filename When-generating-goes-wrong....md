This guide will explain to you how to start a Brisket application from scratch (without the generator). If [Yeoman](http://yeoman.io) stops working, or [generators get banned](https://www.naij.com/641991-just-nigeria-bans-importation-generators.html), or the [zombie apocalypse comes](https://en.wikipedia.org/wiki/Zombie#Zombie_apocalypse), you can still write Brisket apps after reading this guide.

#### Step 1
Make a directory for your new project:

```bash
mkdir new_app
cd new_app
```

#### Step 2
Initialize the project:

```bash
npm init
```

Follow the steps [here](https://docs.npmjs.com/cli/init) or hit Enter until npm stops asking you questions.

#### Step 3
Install the dependencies your project will need:

```bash
npm install --save brisket express
```

#### Step 4
Set up an expressjs server. Make a server.js file with a Brisket Router in it:

```js
// app.js
const Brisket = require('brisket');

const Layout = Brisket.Layout.extend({
  template: '<!DOCTYPE html>\n<html><head><title>New App</title></head><body></body></html>',
  content: 'body'
});

const HelloView = Brisket.View.extend({
  template: 'Hello World!'
});

const Router = Brisket.Router.extend({

  layout: Layout,

  routes: {
    'hello': 'hello'
  },

  hello: function() {
    return new HelloView;
  }

});

new Router();
```

```
// server.js

const express = require('express');
const Brisket = require('brisket');

require('./app');

const server = express()

  .use(express.static(__dirname + '/public'))

  .use(Brisket.createServer())

;

server.listen(8080);
```

Now run:

```js
node server.js
```

You can find your route up at `http://localhost:8080/hello`
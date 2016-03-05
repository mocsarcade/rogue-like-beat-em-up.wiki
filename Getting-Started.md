# Quickstart #

1. Acquaint you with the technologies we use.
2. Introduce you to the architecture we employ.
3. Have fun. :]

![](http://i.giphy.com/fQZX2aoRC1Tqw.gif)

## 0. Install? ##

Node

Git

Atom? Chrome?

## 1. Fork, Clone, Branch ##

#### Get on Github ####

Get an account. It's easy and free.

#### Fork ####

After forking this repository, you'll have your own copy of the code at https://github.com/yourusername/enchiridion.

![How to fork a repository](http://i.imgur.com/jjk64oi.png?1)

#### Get Git ####

Get [git](https://git-scm.com).

#### Clone ####

    $ git clone https://github.com/yourusername/enchiridion

Remember to clone from your fork, using your username!

![](http://bit.ly/1Q2G1fS)

#### Branch ####

    $ get checkout quickstart

This is a branch prepared for this quickstart guide.

## 2. Build ##

#### Get node ####

https://nodejs.org

#### Run build script ####

    npm install
    node build server

#### Troubleshoot ####

Got some errors? It happens.

![](https://media.giphy.com/media/5Zesu5VPNGJlm/giphy.gif)

Check that you're not using an outdated version of Node. Some package managers are distributing outdated versions of Node. You can see what version of node you have by running `node --version`. We support anything greater than or equal to v0.12. If you are running an outdated version, you can install [nvm](https://github.com/creationix/nvm) to handle version-switching.

Delete your `node_modules` directory, and run `npm install` again.

If none of that helps, [leave a comment on this gist](https://gist.github.com/ehgoodenough/29a2421b9e29e98dfc2d) and I'll fix it as fast as I can.

## 3. Code ##

#### Hello World! ####

Open up `index.js`. Type:

```javascript
console.log("Hello World")
```

HOLY SHIT it logged it!

![](http://i.imgur.com/3cQ4OEp.gif)

Note that, while the build server is running, any changes you make to any of the files are reflected immediately on the page via reloading the page. So it's nice to do a half-and-half environment flow, so you can see both the page and your editor.

#### DOM for DOMmies (ha ha) ####

Okay, let's get some React up in here! But first we need to install it.

```bash
$ npm install --save-dev react
$ npm install --save-dev react-dom
```

And then import it into our script.

```javascript
var React = require("react")
var ReactDOM = require("react-dom")
```

And now we can use it!

```javascript
var html = (
    <div>
        <h1>Hello World!</h1>
        <h3>How are you today?</h3>
    </div>
)

ReactDOM.render(html, document.getElementById("mount"))
```

What?! HTML in Javascript??

![](http://i.giphy.com/pXPOApWXuJaMw.gif)

That's right! With a bit of React, we can programmatically generate HTML! It should something like this:

![](http://i.imgur.com/WwMGGHM.png)

#### ####

#### ####
#### ####
#### ####

![](http://i.giphy.com/nNrkgR4Z7RHDW.gif)

## 4. ##

## 5. ##

## 6. ##

## 7. Celebrate ##

Aaaaand you're done! Good work!

![](https://media.giphy.com/media/6heBQSjt2IoA8/giphy.gif)

What's next? Check out our contributing guide, and our open issues.
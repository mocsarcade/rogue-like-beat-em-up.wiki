# Getting Started #

The goal of this guide is to get you started, introducing you to the technologies we use to build this game, and getting an adventurer moving around on the screen (the classic hello world of roguelikes)

![](http://i.giphy.com/fQZX2aoRC1Tqw.gif)

## 0. Install ##

## Installing the Tools ##

#### NodeJS ####

Node is a native javascript interpreter, so you write javascript for not only the browser but also the terminal. You can install it from the binaries provided at [www.nodejs.org](http://nodejs.org). You can also install it via homebrew or aptitude, but be warned this will install it as ``nodejs`` and not ``node``.

To test that you've installed everything correctly, try to access it from the terminal.

    $ node --version
    5.x.x
    $ npm --version
    3.x.x

If they print out their versions, then you've successfully installed them. But if you get any errors, your ``node`` or ``npm`` might not be in your ``PATH``.

#### Git ####

Git is a version control system. We use it to handle saving and sharing your code. It integrates with Github, so you can push you code here. You can install it via [www.git-scm.com](https://git-scm.com).

To test that you've installed everything correctly, try to access it from the terminal.

    $ git --version
    2.x.x

#### Chrome ####

Chrome is an awesome browser. And although our game will be playable on all the browsers, we particularly support Chrome, since we're bundling the game with the chromium executable. You can install it via [www.google.com/chrome](https://www.google.com/chrome).

#### Atom? ####

Atom is an awesome editor. If you don't have a plain-text editor yet, now is a good time to install one! You can use whatever you want, but I recommend Atom. But again, you can use whatever you're most comfortable with.

## 1. Fork, Clone, Branch ##

#### Get on Github ####

We host all our code in repositories here on Github, so you'll need an account if you want to contribute your own code. You can signup for a [free account](https://github.com/join), and if you're a student, you can use the [Student Developer Package](https://education.github.com/pack) to upgrade to an academic account!

#### Fork ####

After forking this repository, you'll have your own copy of the code at https://github.com/yourusername/enchiridion.

![How to fork a repository](http://i.imgur.com/jjk64oi.png?1)

#### Clone ####

    $ git clone https://github.com/yourusername/enchiridion

Remember to clone from your fork, using your username!

![](http://bit.ly/1Q2G1fS)

#### Branch ####

    $ get checkout getting-started

This is a branch prepared for this guide.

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
var mount = (
    <div>
        <h1>Hello World!</h1>
        <h3>How are you today?</h3>
    </div>
)

ReactDOM.render(mount, document.getElementById("mount"))
```

What?! HTML in Javascript??

![](http://i.giphy.com/pXPOApWXuJaMw.gif)

That's right! With a bit of React, we can programmatically generate HTML! It should something like this:

![](http://i.imgur.com/WwMGGHM.png)

#### Using Components ####

The coolest part of React, though, is that we can define our own custom components, which are composed of other bits of HTML, CSS and JS, which we can reuse throughout our code. Included in the `getting-started` branch is some code like that, which lives in the `./scripts/render` directory.

```javascript
var AspectRatioFrame = require("./scripts/render/AspectRatioFrame.js")

var mount = (
    <AspectRatioFrame width={320} height={180}>
        <h1>Hello World!</h1>
        <h3>How are you today?</h3>
    </AspectRatioFrame>
)
```

Which should look something like this:

![](http://i.imgur.com/G4H4Qoi.png)

The `AspectRatioFrame` component, when given a width and height, will resize itself (and all of the content inside of it) to fit the screen, while maintaining those dimensions. Handy, huh?

![](http://i.imgur.com/6nZ6uPf.gif)

#### Entity ####

Also provided is the `Entity` component, which we'll be using for just about everything.

```javascript
var Entity = require("./scripts/render/Entity.js")
var AspectRatioFrame = require("./scripts/render/AspectRatioFrame.js")

var mount = (
    <AspectRatioFrame width={320} height={180}>
        <Entity/>
    </AspectRatioFrame>
)
```

Do you see a little untextured square in the corner? That's an entity! And just like the `AspectRatioFrame`, we can pass parameters to `Entity`.

![](http://i.imgur.com/PAtWOEV.png)

```javascript
var adventurer = {
    position: {x: 2, y: 2},
    color: "#C00",
}

var mount = (
    <AspectRatioFrame width={320} height={180}>
        <Entity data={dungeon}/>
    </AspectRatioFrame>
)
```

We can position the entity along our grid using the `position` attribute, and color the entity using the `color` attribute. A full list of all the attributes that the `Entity` component supports are detailed in the documentation.

![](http://i.imgur.com/qisxEHc.png)

#### Class ####

So my favorite part of React is how we can declaratively establish how we want to render the game using our HTML. And from then on, we can just manipulate the state of the game using JS, and it'll automatically update the HTML!

![](http://i.imgur.com/iZcUNxH.gif)

Buuuuut as it stands right now, the HTML we're generating is static; we can't update it. We need to convert HTML to a dynamic component, like this:

```javascript
var Mount = React.createClass({
    render: function() {
        return (
            <AspectRatioFrame width={320} height={180}>
                <Entity data={entity}/>
            </AspectRatioFrame>
        )
    }
})

var render = ReactDOM.render(<Mount/>, document.getElementById("mount"))
```

And now that it's dynamic react, and not static react, we can use it as a component, like we did with `AspectRatioFrame` and `Entity`. Which is important for our game loop.

#### Game Loop ####

So up at the top of the page, import Afloop.

```javascript
var Afloop = require("afloop")
```

And then make a loop.

```javascript
var loop = new Afloop(function() {
    adventurer.position.x += 0.1
    render.forceUpdate()
})
```

![](http://i.imgur.com/1Z2Yq2M.gif)

#### Input ####

Up at the top, import Keyb.

```javascript
var Keyb = require("keyb")
```

And use it in the loop.

```javascript
var loop = Afloop(function() {
    if(Keyb.isJustDown("<up>")) {
        adventurer.position.y -= 1
    } if(Keyb.isJustDown("<down>")) {
        adventurer.position.y += 1
    } if(Keyb.isJustDown("<left>")) {
        adventurer.position.x -= 1
    } if(Keyb.isJustDown("<right>")) {
        adventurer.position.x += 1
    }
    render.forceUpdate()
})
```

![](http://i.imgur.com/fb1dPHv.gif)

#### A better adventurer ####

We don't want a boring square forever. Let's import an image!

```javascript
var image = require("./images/shapes/entities/0.png")
console.log(image)
```

Which will log something like this:

```
data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAYAQMAAADJbu9PAAAABlBMV…DUP2Eo/sNQfI+h+AlIpPwDg9oHBp4fDDw1DBwKDBIGyDoBN70Pb2m0Lv0AAAAASUVORK5CYII=
```

This is a Data URI, a base-64 encoded version of our image! We can pass this to entity to give it an image.

```javascript
var adventurer = {
    position: {x: 2, y: 2},
    shape: require("./images/shapes/entities/0.png"),
    color: "#C00",
}
```

The graphics were put together at the [Oryx Design Lab](http://oryxdesignlab.com/ultimate), and we use them as a mask.
![](http://i.imgur.com/nWw25R0.png)

But we're not done yet, we can also add a transition property

```javascript
var adventurer = {
    position: {x: 2, y: 2},
    shape: require("./images/shapes/entities/0.png"),
    transition: {duration: 0.2},
    color: "#C00",
}
```

And now, whenever the entity is moved, they take 0.2 seconds to transition between their positions.

![](http://i.imgur.com/Z8CTJWb.gif)

#### Object Oriented ####

So, like, ECMA6 came out, and I was all like:

![](https://media.giphy.com/media/nNrkgR4Z7RHDW/giphy.gif)

Because now we can use proper javascript classes. Like so:

```javascript
class Adventurer {
    constructor() {
        this.position = {x: 2, y: 2}
        this.shape = require("./images/shapes/entities/0.png")
        this.transition = {duration: 0.2}
        this.color = "#C00"
    }
}

var adventurer = new Adventurer()
```

This refactor affords us a lot, because now we can instantiate multiple instances of a given class (like monsters), employ encapsulation to handle data, and extend classes via inheritance.

We can also refactor our updating function as a method of our class.

```js
class Adventurer {
    constructor() {
        this.position = {x: 2, y: 2}
        this.shape = require("./images/shapes/entities/0.png")
        this.transition = {duration: 0.2}
        this.color = "#C00"
    }
    update() {
        if(Keyb.isJustDown("<up>")) {
            this.position.y -= 1
        } if(Keyb.isJustDown("<down>")) {
            this.position.y += 1
        } if(Keyb.isJustDown("<left>")) {
            this.position.x -= 1
        } if(Keyb.isJustDown("<right>")) {
            this.position.x += 1
        }
    }
}
```

```js
var loop = Afloop(function() {
    adventurer.update()
    render.forceUpdate()
})
```

## X. Celebrate ##

Aaaaand you're done! Good work!

![](https://media.giphy.com/media/6heBQSjt2IoA8/giphy.gif)

What's next? Time to start [[Contributing]]!
# Documentation #

### [The Entity Component](https://github.com/ehgoodenough/enchiridion/blob/master/source/scripts/render/Entity.js) ###

```jsx
<Entity data={entity}/>
```

![](http://i.imgur.com/cHjL9zn.png)

Where `entity` is an object of properties for rendering the entity, listed below:

#### `entity.position` ####

- Renders to: `position`, `top`, `left`
- Defaults to: `position: {x: 0, y: 0}`

```jsx
<Entity data={{position: {x: 1}}}/>
```

![](http://i.imgur.com/OiI65RJ.png)

```jsx
var entity = {position: {y: 1}}
<Entity data={entity}/>
```

![](http://i.imgur.com/DQNtb3K.png)

```jsx
<Entity data={{position: {x: 1, y: 1}}}/>
```

![](http://i.imgur.com/htKoCSF.png)

#### `entity.width` and `entity.height` ####

- Renders to: `width`, `height`
- Defaults to: `width: 1` and `height: 1`

```jsx
<Entity data={{width: 2}}/>
```

![](http://i.imgur.com/u70FPqa.png)


```jsx
<Entity data={{height: 2}}/>
```

![](http://i.imgur.com/75IHSDe.png)

```jsx
<Entity data={{width: 2, height: 2}}/>
```

![](http://i.imgur.com/kDvB1jK.png)

#### `entity.anchor` ####

- Renders to: `margin-top`, `margin-left`
- Defaults to: `anchor: {x: 0, y: 0}`

```jsx
<Entity data={{
    width: 2, height: 2,
    position: {x: 1, y: 1},
    anchor: {x: 0, y: 0},
}}/>
```

![](http://i.imgur.com/W8KphyN.png)

```jsx
<Entity data={{
    width: 2, height: 2,
    position: {x: 1, y: 1},
    anchor: {x: 1, y: 1}, // !!
}}/>
```

![](http://i.imgur.com/IVgJYzt.png)

```jsx
<Entity data={{
    position: {y: 1},
    anchor: {y: 0},
    height: 3,
}}/>
```

![](http://i.imgur.com/YCHDVoK.png)

```jsx
<Entity data={{
    position: {y: 1},
    anchor: {y: 0.5}, // !!
    height: 3,
}}/>
```

![](http://i.imgur.com/PofsYpE.png)

#### `entity.color` ####

- Renders to: `background-color`
- Defaults to: `color: undefined`

```jsx
<Entity data={{color: "orange"}}/>
```

![](http://i.imgur.com/CcpZIfT.png)

#### `entity.texture` ####

- Renders to: `background-image`, `background-size`, `background-position`, `background-repeat`
- Defaults to: `texture: undefined`

```jsx
<Entity data={{texture: "./image.png"}}/>
```

#### `entity.shape` ####

- Renders to: `mask-image`, `mask-size`, `mask-position`, `mask-repeat`
- Defaults to: `shape: undefined`

```jsx
<Entity data={{shape: "./image.png"}}/>
```

#### `entity.transition` ####

- Renders to: `transition-property`, `transition-duration`, `transition-delay`, `transition-timing-function`
- Defaults to: `transition: undefined`

```jsx
<Entity data={{transition: true}}/>
```

```jsx
<Entity data={{transition: {duration: 1, delay: 0.5, timing: "ease"}}/>
```

#### `entity.skew` ####

- Renders to: `transform skewX()`, `transformOrigin`
- Defaults to: `skew: undefined`

#### `entity.rotation` ####

- Renders to: `transform rotateZ()`, `transformOrigin`
- Defaults to: `rotation: undefined`

#### `entity.direction` ####

- Renders to: `transform scaleX`, `transformOrigin`
- Defaults to: `direction: undefined`

#### `entity.stack` ####

- Renders to: `z-index`
- Defaults to: `stack: 0`

#### `entity.opacity` ####

- Renders to: `opacity`
- Defaults to: `opacity: 1`

#### `entity.onClick` ####

- Renders to: `onClick`
- Defaults to: `onClick: function() {}`

#### `entity.onDoubleClick` ####

- Renders to: `onDoubleClick`
- Defaults to: `onDoubleClick: function() {}`
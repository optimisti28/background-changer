# Background Changer

A small React app. Click a color button and the page background changes.

## Built with
React, Vite, Tailwind CSS

## React concepts used

### Component
A function that returns UI. Here, `App` is a component.

### JSX
Lets us write HTML-like code inside JavaScript.

### Hooks
Special React functions, starting with `use`, that give extra powers to a component.

### useState
A hook that stores a value which can change.
`const [color, setColor] = useState("olive")`
- `color`: the current value
- `setColor`: the function that changes it
- `"olive"`: the starting value

Changing a normal variable does not update the screen. Calling `setColor` with a new color makes React render again.

### onClick
Runs a function when a button is clicked: `onClick={() => setColor("red")}`

The arrow function makes it run only on click, not while the page is loading.

### Dynamic style
`style={{ backgroundColor: color }}`
The background follows the value of `color`.

## Run it
```
npm install
npm run dev
```
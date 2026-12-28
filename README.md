# Square and Circle

A small React app that shows a blue circle centered inside a yellow square, drawn only with CSS.

The heading in the app is spelled "Sqaure & Circle" on purpose, to match the design this task is based on.

## Features

- The circle stays round and centered at every screen size.
- The shapes shrink to fit very narrow screens.

## Built with

- React 18 (function component)
- Create React App
- Plain CSS

## Run it locally

You need [Node.js](https://nodejs.org) 18 or later.

```bash
git clone https://github.com/VishwasNigam02/xsquarecircle.git
cd xsquarecircle
npm install
npm start
```

The app opens at http://localhost:3000. To create a production build, run `npm run build`.

## How it works

- `src/App.js` shows the heading and a `circle` div inside a `square` div.
- `src/App.css` draws the shapes. `aspect-ratio: 1` keeps the square's sides equal, Flexbox centers the circle, and `border-radius: 50%` makes it round.

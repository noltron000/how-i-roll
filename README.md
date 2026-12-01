[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)
[![GitHub Pages deployment status](https://img.shields.io/github/actions/workflow/status/noltron000/how-i-roll/deploy.yml?branch=main&label=GitHub%20Pages)](https://github.com/noltron000/how-i-roll/actions/workflows/deploy.yml)

# How I Roll
*This project is [**live on the web**](https://projects.nebuloid.dev/how-i-roll/)!*

This app is *How I Roll*.
It's a progressive web app (PWA) that can simulate dice rolls.
Being a PWA, it is mobile friendly!
Made with CRA (Create React App) and later updated to use Vite.

Below is a screenshot of the website...

<div align='center'>
	<img
		width='280'
		src='public/3d6.png'
		alt='How I Roll after rolling 3d6'
	/>
</div>

### Intensive Project
This project was made for the intensive project course @[Make School](https://make.sc/), focusing on three key tools:
- Agile Development
- Progressive Web Apps
- React.js

## Deploying to GitHub Pages
Pushes to `main` build and deploy the site through GitHub Actions.
In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.
The production site is published at https://projects.nebuloid.dev/how-i-roll/.

## Another Dice App!?
There are plenty of dice apps, but sometimes a simple one is all you need.
*How I Roll* is an open-source browser dice roller with shake and swipe controls on mobile.
After your first visit, it can also work offline!

## Instructions
If you want to learn how to use the website, follow these instructions:
1. visit the website
1. each of the images at the bottom represent different dice
1. enter a number for the input on one or many of these dice
1. click "roll dice"
	- if you are on a mobile device, you can shake your phone instead of clicking the button.

*Note: this website is 100% PWA.*
*Once you visit it, you can access the website even while you are offline!*

## Set Up for Development
If you are a developer, you can set this repository up locally by following just a few steps:
1. clone or fork this repository
1. `cd` to the repository root in your terminal
1. run `corepack yarn install`
1. run `yarn dev`
1. visit `http://localhost:5173/` in a web browser of your choice
1. run `yarn test` to execute the test suite

## Sources
1. [Wikipedia](https://en.wikipedia.org/wiki/Dice_notation)

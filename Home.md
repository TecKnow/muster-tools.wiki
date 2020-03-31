# Purpose

This is a tool to facilitate assigning players to tables in multi-table, open-signup gaming events such as are often found at game days and conventions.

# Motivation

My (David P. Perkins) friendly local gaming store (FLGS) runs approximately ten tables of Adventurer's League (AL) Dungeons and Dragons (D&D) on its weekly AL night.  It also prioritizes walk-in play.  The community has determined that semi-random tables each week are the best way to facilitate that.  Players sign in using a Google Form and they are distributed to tables via a Google Sheet.  This is time-consuming and error-prone, and the purpose of this project is to make it go more smoothly.

# Existing alternatives

## Why don't you just use Warhorn?

Warhorn serves a very different use-case.  First, it is not designed to prioritize walk-ins.  It is for managing advance sign-ups.  You could use Warhorn effectively to issue tickets for an event with space for, say, 100 players.  When they gather, muster, for the event where should they go?  If the event is a D&D or Pathfinder session, there won't be a single table with 100 players at it.  That step is where Warhorn has little to offer, and this package is meant to serve.

## What about a wedding seating program?

From a technical perspective, those are very cool! The user can program in the shape of the venue and constraints about whom each guest should and should not sit near, and the system will use the power of math to try and produce a satisfactory seating chart.  Unfortunately, not only are they overkill for this use case in a general sense, needing information about the shape of the venue and each guest means that they're not well suited to accommodate walk-ins or events with one-time or frequently changing attendees.

# Technical information

## Third-party dependencies

### Production dependencies

* This project was bootstrapped with [Create React App](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app).
* This project uses [Redux](https://redux.js.org/) and [Immutable.js](https://immutable-js.github.io/immutable-js/) for state management.
* This project uses [Redux Forms](https://redux-form.com/8.3.0/) to integrate forms with the redux state store.
* This project uses [Material-UI](https://material-ui.com/) as its UI toolkit.
* This project uses [React Beautiful DND](https://github.com/atlassian/react-beautiful-dnd) for drag & drop support.
    * We have some insight into [[combining Material-UI and React Beautiful DND | Beautiful-Material]]

### Test dependencies

* The tests for this project use [chai-immutable](https://github.com/astorije/chai-immutable) to get assertions that work on immutable.js objects.
* That means this project uses the [chai](https://www.chaijs.com/) assertions library.
* [Jest](https://jestjs.io/) is the test runner provided by [Create React App](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app).

### Development dependencies
*  This project uses [ESLint](https://eslint.org/) for code sanity checks.
*  This project uses [Prettier](https://prettier.io/) to format code.
*  This project uses [Husky](https://github.com/typicode/husky) for git hooks.
*  This project uses [pretty-quick](https://prettier.io/) and Husky to apply prettier to staged files.
*  This project uses [lint-staged](https://github.com/okonet/lint-staged) to apply ESLint to JavaScript files pre-commit. 
*  There is a [Sublime](https://www.sublimetext.com/) project file in version control for convenience.
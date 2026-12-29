# JobOrbit

A responsive job search portal built with React.js. Users can search jobs by role and location, open a job's details, and keep track of the jobs they have applied to.

**Live demo:** https://frontend-job-orbit.vercel.app

## Features

- Search jobs by role and location
- Job details page
- Pagination for long job lists
- Applied jobs saved in `localStorage`, so they stay after a page refresh
- Responsive layout for desktop and mobile

## Tech stack

React.js, JavaScript (ES6), Bootstrap, CSS3, Vite. Deployed on Vercel.

## Run locally

```bash
git clone https://github.com/delfin-d/frontend-job-board.git
cd frontend-job-board
npm install
npm run dev
```

## Problem solved

A Vercel build failed because of a Bootstrap import. I traced it to the root cause, fixed it, and now run `npm run build` before every push.

## Author

Delfin D | [LinkedIn](https://linkedin.com/in/delfin-d) | [Portfolio](https://delfin-portfolio-nine.vercel.app)

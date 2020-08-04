## Technology Stack
This site was built with: 
* Airtable API
* React.js
* HTML & CSS (Styled-Components)


## Core Features
### Airtable CMS
I wanted to create an easy content management system for my project showcase. 

In the past, I have built out separate pages from scratch for each project, a tedious and time consuming process that made maintaining my personal sites a hassle. This time, I opted for a low-friction system that uses an Airtable base as my database + the very easy to use REST-ful Airtable API to fetch project content on page-load. 

So now, making updates or additions to projects and the content of projects is a very straightforward process inside Airtable, requiring no changes to my code.

### Responsive Design
* mobile-first
* progressive web-app (so has some limited offline capability)

### Minimal UI / UX 
Modern websites have settled into a set of standard design aesthetics. I chose not to veer too far off the beaten track with this professional site. All code for this site is my own, but credit to the website design goes to [Brittany Chiang](https://brittanychiang.com/#projects) from whose site I borrowed some specific features. 
* Vertical social links 
* Dark all-page one color theme throughout the site
* single-page scroll through site sections

Some specific additions / changes I implemented on this site were:  
* Dark / light UI toggle ability
* Copy email to clipboard

### Light Mode with Context and LocalStorage
My site is dark-mode first, with the option for the user to toggle to light mode. 

I implemented this with the help of styled-components' `ThemeProvider`, `createGlobalStyle`, and a custom React Hook `useDarkMode`. I store the state of the mode in `localStorage` so that the app loads the mode preference when they revisit the site on the same browser.

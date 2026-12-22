# ApplyWise — AI Job Application Organiser

A small tool I built because I would actually use it: I am applying for graduate roles and every advert has a different closing date, portal and skill list.

## What it does
- Paste any job advert and it extracts the role title, closing date and required skills automatically
- Organises applications by urgency (most urgent first, colour-coded)
- Lets you tick off applications once submitted
- Saves everything in the browser (localStorage), so nothing is lost on refresh
- Comes pre-loaded with my real current applications

## How to run
Open `index.html` in any browser. No installation, no server.

## Built with
HTML, CSS and JavaScript. The extraction uses pattern matching for dates and a skills dictionary, which I plan to extend with a real AI API to summarise adverts and score my CV against each role.

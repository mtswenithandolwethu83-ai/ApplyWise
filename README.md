# ApplyWise — AI Notes Organiser

A small AI-powered organiser I would actually use. I am applying for graduate roles, running a nail business and building projects at the same time, and my notes for all three live in different places with different deadlines.

Live demo: https://mtswenithandolwethu83-ai.github.io/ApplyWise/

## What it does
- Paste messy notes, a voice-note transcript or a job advert
- It returns a short summary of the notes
- It extracts action items, with an owner and a due date where the text gives them
- Action items from all your notes are kept in one list, sorted most urgent first and colour-coded
- Tick items off when done; everything is saved in the browser (localStorage)
- Includes a "Try a sample" button with three sample note sets

## How to run it
Open the live link above, or open `index.html` in any browser. No installation, no server, no API key.

## Decisions I made and why
- One single HTML file with HTML, CSS and JavaScript, so it runs anywhere and can be hosted free on GitHub Pages.
- I used pattern matching for dates (full dates, "tomorrow", weekdays) and action verbs instead of calling a paid AI API, so the tool works offline, costs nothing and has no API key to leak.
- Items with no clear owner are labelled "Unassigned" and items with no date say "No due date found" instead of guessing, because a wrong date is worse than no date.
- Sorting by urgency, not by when notes were added, because what matters is what is due first.

## How I used AI to build it
I used an AI assistant to plan the tool, generate the first version of the code, and then upgrade it after reading the full brief. I tested every version myself in the browser with real notes from my job applications, my nail business bookings and my project planning, and checked that the summaries, owners and dates it extracted were correct.

## One place the AI got it wrong
The first version only organised job adverts. It did not summarise general notes or extract owners, because I had built it from the short advert instead of the full brief. I caught this by reading the job specification PDF before submitting, then rebuilt the extraction to handle any messy notes, added owner and due-date detection, and added the three sample note sets the brief requires. The date logic also needed fixing: a weekday like "Saturday" in a sentence about a client appointment was being treated as a deadline, so I made the tool only attach dates to action items.

## What I would improve with more time
- Connect a real AI model through an API for better summaries and smarter action extraction
- Let users edit an action item's owner and date after extraction
- Group action items by project
- Add reminders before items are due
- Add user accounts so notes sync across devices

## Sample notes
See `samples.md` for the three sets of notes I tested with.

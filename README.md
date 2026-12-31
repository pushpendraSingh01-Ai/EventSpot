# EventSpot

## Project overview

EventSpot is a responsive front-end prototype for discovering and booking local cultural and community events in India. It presents events such as garba nights, devotional gatherings, live music, and comedy shows, with tools to filter listings and preview a seat booking.

## Project objectives

- Make it easy for visitors to find local events by location, category, date, and budget.
- Present useful event details, including the organizer, venue, time, and ticket price.
- Demonstrate a simple event-booking flow for attendees.
- Provide an entry point for organizers who want to list events.

## Features

- Responsive event discovery page with upcoming-event highlights.
- Four sample event listings in cultural, devotional, music, and comedy categories.
- Filters for location, category, earliest date, and maximum price, plus a reset control.
- Light and dark themes; the selected theme is saved in browser local storage when available.
- Sign-up and log-in dialogs with basic form validation, and a signed-in header state.
- Booking dialog for selecting a venue and one to six seats, with a calculated total.
- Booking confirmation summary shown after submission.
- Responsive layouts for desktop, tablet, and mobile screens.

## Technologies

- HTML5 for the page structure and dialogs.
- CSS3 for styling, themes, and responsive layouts.
- Vanilla JavaScript for sample data, filtering, rendering, theme switching, and demo account and booking interactions.
- Google Fonts and externally hosted event images for visual assets.

## How it works

The event records are stored in a JavaScript array in `index8.html`. JavaScript filters and sorts those records based on the visitor's selections, then updates the event list and upcoming-event highlights. Booking requires the demo sign-in state; attendees can then select a venue and seat count and view a calculated confirmation summary.

## Run the project

1. Open `index8.html` in a modern web browser.
2. Use the filters to find events.
3. Select **Sign up** or **Log in** to try the demo account flow.
4. Choose **Book now**, select a venue and number of seats, and confirm the booking.

No build step or package installation is required. An internet connection may be needed to load the external fonts and images.

## Scope and limitations

This is a front-end demonstration, not a production booking service. Event data is hard-coded sample content; account forms do not authenticate or store accounts; bookings are not saved or sent to an email address; and there is no payment processing, organizer dashboard, or server/API integration. The confirmation dialog is only a local interface demonstration.

## Possible future improvements

- Connect event listings, accounts, and bookings to a backend and database.
- Add real authentication, payment processing, and email confirmations.
- Provide working organizer tools for creating and managing events.
- Add booking persistence, availability checks, and cancellation handling.
- Replace sample event records with current, verified listings.

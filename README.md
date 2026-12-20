# Laundromart

A laundry-service booking interface built with HTML, CSS and vanilla JavaScript. Visitors can select services, review a running total and submit booking details through EmailJS.

## Features

- Service selection with add/remove interactions
- Dynamic cart rows and serial numbering
- Automatic total calculation
- Booking form with client-side feedback states
- EmailJS integration for booking confirmation
- Responsive layout and custom service imagery

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- EmailJS

## Project structure

```text
Laundromart/
├── images/
├── index.html
├── script.js
├── style.css
└── README.md
```

## Run locally

```bash
git clone https://github.com/shreesh0907/Laundromart.git
cd Laundromart
```

Open `index.html` in a browser, or use VS Code Live Server.

## Configuration

The booking flow uses EmailJS from the browser. Confirm that the EmailJS SDK is loaded in the page and that the service, template and public-key configuration match the account before testing live email delivery. Never place private service credentials in client-side code.

## Development notes

The cart and total are maintained in `script.js`. After a successful booking, the interface should clear both the visible cart and its internal row references so the next booking starts with a clean state.

---

A frontend project by Shreesh Pandey.

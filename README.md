# Birthday RSVP Card

A cute, teddy-bear-themed digital invitation and RSVP page for a birthday or baby-shower celebration. Guests can view the invitation, enter their details, and submit their attendance response.

## App

- **Hosted invitation:** [Open the RSVP invitation on GitHub Pages](https://darknight1028.github.io/birthday-RSVP-Card/baby-shower-invitation-teddy-rsvp-connected.html)
- **Invitation HTML file:** [View the HTML source](./baby-shower-invitation-teddy-rsvp-connected.html)
- **Source repository:** [DARKNIGHT1028/birthday-RSVP-Card](https://github.com/DARKNIGHT1028/birthday-RSVP-Card)

> The hosted link works once GitHub Pages is enabled for this repository and the `main` branch is selected as the publishing source. GitHub Pages may take a few minutes to publish changes.

## Features

- Teddy-bear-inspired invitation design.
- RSVP form for guest name, attendance status, and phone number.
- Google Apps Script integration intended to save submissions to Google Sheets.
- Optional WhatsApp message handoff for RSVP details.

## RSVP data

The connected Google Apps Script is configured to write RSVP submissions to a Google Sheet with these columns:

| Column | Description |
| --- | --- |
| Timestamp | Date and time the RSVP is received |
| Guest Name | Guest's name |
| RSVP Status | Attendance response |
| Phone Number | Guest's contact number |

## Project files

| File | Description |
| --- | --- |
| `baby-shower-invitation-teddy-rsvp-connected.html` | Main invitation and RSVP page |
| `README.md` | Project overview and usage notes |

## Run locally

1. Download the HTML file from this repository.
2. Open it in a modern web browser.
3. Submit a test RSVP and check the connected Google Sheet.

## Notes

- The Google Apps Script web app must be deployed and authorized for the form integration to work.
- Keep the Apps Script endpoint and spreadsheet details out of public documentation where possible.
- The WhatsApp handoff requires a valid WhatsApp phone number in the page configuration.

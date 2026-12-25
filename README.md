# Zafran's 1st Birthday Invitation

A digital invitation for Zafran's first birthday celebration, with separate RSVP and birthday-wish submissions.

## Open the invitation

- **Live invitation:** [View Zafran's 1st Birthday Invitation](https://darknight1028.github.io/birthday-RSVP-Card/zafran-1st-birthday%20%281%29.html)
- **HTML source:** [zafran-1st-birthday (1).html](./zafran-1st-birthday%20%281%29.html)
- **GitHub repository:** [DARKNIGHT1028/birthday-RSVP-Card](https://github.com/DARKNIGHT1028/birthday-RSVP-Card)

## Features

- Digital first-birthday invitation.
- RSVP form for guest name, attendance, and phone number.
- Separate birthday-wish submission form.
- Google Apps Script integration for saving submissions to Google Sheets.

## Google Sheets data routing

RSVPs and birthday wishes are stored in **separate tabs** in the connected Google spreadsheet.

### RSVP tab

| Column | Description |
| --- | --- |
| Timestamp | Date and time the RSVP is received |
| Guest Name | Guest's name |
| RSVP Status | Attendance response |
| Phone Number | Guest's contact number |

### Wishes tab

| Column | Description |
| --- | --- |
| Timestamp | Date and time the wish is received |
| Guest Name | Guest's name |
| Birthday Wish | Message submitted by the guest |

A birthday wish is routed to the **Wishes** tab, while an attendance response is routed to the **RSVP** tab.

## Apps Script setup and deployment

1. Open the Google Apps Script project connected to the spreadsheet.
2. Save the latest script containing the separate RSVP and wishes handlers.
3. Run `setupSheets()` once to create or initialize the `RSVP` and `Wishes` tabs.
4. Open **Deploy → Manage deployments**.
5. Edit the Web App deployment, select **New version**, and deploy it.
6. Test one RSVP and one birthday wish, then confirm each appears in its correct tab.

## Project files

| File | Description |
| --- | --- |
| `zafran-1st-birthday (1).html` | Zafran's birthday invitation, RSVP, and wishes page |
| `README.md` | Project overview, data routing, and setup instructions |

## Run locally

1. Download `zafran-1st-birthday (1).html`.
2. Open it in a modern web browser.
3. Submit a test RSVP or birthday wish and check the corresponding Google Sheets tab.

## Notes

- GitHub Pages must be enabled for the repository.
- After committing changes, allow GitHub Pages a few minutes to publish them. Refresh the browser if the page looks unchanged.
- The RSVP and wishes forms depend on the Google Apps Script web app being deployed and authorized correctly.
- Do not publish private spreadsheet credentials or other sensitive configuration in this repository.

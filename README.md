# Zafran's 1st Birthday Invitation

A digital invitation and RSVP management website for Zafran's first birthday celebration. Guests can respond to the invitation and send birthday wishes, while the admin dashboard keeps submissions organized.

## Open the pages

- **Live invitation:** [View Zafran's 1st Birthday Invitation](https://darknight1028.github.io/birthday-RSVP-Card/zafran-1st-birthday%20(1).html)
- **Admin dashboard:** [Open the RSVP Admin Dashboard](https://darknight1028.github.io/birthday-RSVP-Card/admin.html)
- **Invitation HTML source:** [zafran-1st-birthday (1).html](./zafran-1st-birthday%20(1).html)
- **Admin HTML source:** [admin.html](./admin.html)
- **GitHub repository:** [DARKNIGHT1028/birthday-RSVP-Card](https://github.com/DARKNIGHT1028/birthday-RSVP-Card)

## Guest features

- Digital first-birthday invitation.
- RSVP form for guest name, attendance, and phone number.
- Separate birthday-wish submission form.
- Submissions are sent to Google Apps Script and saved in Google Sheets.

## Admin dashboard

The admin page is designed for desktop and mobile screens.

- Password-protected admin login.
- Guest RSVP list with attendance, pax, phone number, and submission date.
- Summary cards for total replies, guests coming, guests not coming, and expected pax.
- Birthday wishes list.
- Select and delete individual records or delete selected records in bulk.
- Export guest data as CSV or PDF.
- Mobile-friendly guest and wishes cards for easier viewing on phones.

Open the [Admin Dashboard](https://darknight1028.github.io/birthday-RSVP-Card/admin.html) to manage submissions.

## Google Sheets data routing

RSVPs and birthday wishes are stored in **separate tabs** in the connected Google spreadsheet.

### RSVP tab

| Column | Description |
| --- | --- |
| Timestamp | Date and time the RSVP is received |
| Guest Name | Guest's name |
| RSVP Status | Attendance response |
| Phone Number | Guest's contact number |
| Pax | Number of guests, when collected by the RSVP form |

### Wishes tab

| Column | Description |
| --- | --- |
| Timestamp | Date and time the wish is received |
| Guest Name | Guest's name |
| Birthday Wish | Message submitted by the guest |

A birthday wish is routed to the **Wishes** tab, while an attendance response is routed to the **RSVP** tab.

## Google Apps Script Web App connection

The admin dashboard (`admin.html`) is configured to use this Web App endpoint:

```text
https://script.google.com/macros/s/AKfycbxSZFBMNBBwbVdcLJ6Lm1bIYLAN9RcRRVSx9OnNxeBIGpJNK4w-fYwQCFNKGvOwOUvfHg/exec
```

The dashboard sends its admin login, guest-list, deletion, and wishes requests to this endpoint. Keep the endpoint in sync if you create a new Apps Script deployment URL.

## Apps Script setup and deployment

1. Open the Google Apps Script project connected to the spreadsheet.
2. Save the latest script containing the RSVP and birthday-wishes handlers.
3. Run `setupSheets()` once if the script uses it to create or initialize the `RSVP` and `Wishes` tabs.
4. Open **Deploy → Manage deployments**.
5. If you change the deployment, select **New version**, deploy it, and update the endpoint in `admin.html` and this README.
6. Test one RSVP and one birthday wish, then confirm each appears in its correct tab.
7. Open the admin dashboard and verify that login and records load.

## Project files

| File | Description |
| --- | --- |
| `zafran-1st-birthday (1).html` | Birthday invitation, RSVP, and wishes page |
| `admin.html` | Password-protected, responsive admin dashboard |
| `README.md` | Project overview, page links, and setup instructions |

## Run locally

1. Download the invitation HTML file and `admin.html`.
2. Open the relevant HTML page in a modern web browser.
3. The pages still require the configured Google Apps Script Web App to save or retrieve live submissions.

## Notes

- GitHub Pages must be enabled for the repository.
- After committing changes, allow GitHub Pages a few minutes to publish them. Refresh the browser if the page looks unchanged.
- RSVP and wishes features depend on the Google Apps Script Web App being deployed and authorized correctly.
- Keep admin credentials and private spreadsheet details out of public repository files.

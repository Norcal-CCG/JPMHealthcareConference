# JPM Healthcare Conference room reservations

Three parts:
- **Google Sheet**: stores the bookings. The team reviews requests here.
- **Code.gs** (Apps Script): checks that a slot is free and saves each request.
- **index.html** (GitHub Pages): the form. It's embedded on healthpeakbayarea.com in an iframe.

## 1. Sheet and Apps Script

1. Create a Google Sheet, for example "JPM 2027 Reservations". Open **Extensions → Apps Script**, delete the starter code, and paste in `Code.gs`.
2. In `CONFIG`, set these:
   - `NOTIFY_EMAILS`: team inboxes that should get an alert for each new request
   - `REPLY_TO`: where guests' replies should go, probably Zoë
   - `CHECK_IN`: where guests check in (the brief left this blank)
3. Save. Choose `setup` from the function menu and click **Run**, then approve the permissions. This creates the **Bookings** tab with columns and a Status dropdown.
4. Click **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Copy the URL. It ends in `/exec`.

   If your Google Workspace blocks "Anyone" access, deploy from an account that allows it.
5. If you change `Code.gs` later, go to **Deploy → Manage deployments → Edit → Version: New version**. This keeps the same URL.

Emails are sent from the account that owns the script. Guest replies go to `REPLY_TO`.

## 2. Form (GitHub Pages)

1. In `index.html`, paste the `/exec` URL into `API_URL`. While it's blank, the form runs in preview mode with fake bookings.
2. Push the file to a repo, for example `jpm-reserve`. Then go to **Settings → Pages → Deploy from branch (main, root)**.
3. The form will be live at `https://YOURNAME.github.io/jpm-reserve/`.

Add `?bare` to the URL to show only the form card, without the dark header and contact footer. Use this if the WordPress page already has the headline and copy.

## 3. Embed in WordPress (Avada Code Block)

```html
<iframe id="jpm-reserve"
  src="https://YOURNAME.github.io/jpm-reserve/"
  title="Reserve your space at the J.P. Morgan Healthcare Conference"
  style="width:100%;border:0;min-height:1400px;display:block"
  loading="lazy"></iframe>
<script>
(function () {
  var f = document.getElementById('jpm-reserve');
  var ORIGIN = 'https://YOURNAME.github.io';
  window.addEventListener('message', function (e) {
    if (e.origin !== ORIGIN || !e.data) return;
    if (e.data.type === 'jpm-reserve-height') f.style.height = e.data.height + 'px';
    if (e.data.type === 'jpm-reserve-scroll') f.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
})();
</script>
```

The iframe resizes itself to fit the form, so there's no inner scrollbar. After someone submits, the page scrolls back up to the thank-you message.

## How the booking rules work

- A guest can pick up to 2 slots, and they must be back to back. The form enforces this, and the script checks it again on the server.
- Slots held by a request marked **Pending** or **Confirmed** show as striped "Booked" for everyone. The form refreshes availability every 60 seconds.
- If two people submit the same slot at the same moment, the script handles them one at a time (`LockService`). The second person gets a "someone just requested that time" message, and their slot grid updates.
- Change a row's Status to **Declined** or **Cancelled** to free its slots.
- To block time by hand (VIP, setup, cleaning), add a row with Status, Space, Date, and Slots. Slots look like `10:00, 10:30`. Space and Date must match the labels exactly.
- To send a confirmation, click a row, then choose **Reservations → Send confirmation for selected row**. You'll see a preview of the brief's email template first. Sending marks the row Confirmed and adds a timestamp.
- The RSVP # column numbers requests in the order they arrive. Use it to track the first 100 for the amenity credit.

## Team view and day-of check-in

1. In Apps Script, click **+ → HTML**, name the file `Checkin`, and paste in `Checkin.html`.
2. Run **Set up / repair sheet**. This adds the **Checked in** column.
3. Publish a new version: **Deploy → Manage deployments → Edit → New version**.
4. In the sheet, open **Reservations → Show check-in link** and share that link with the event team. No Google account is needed to use it.

The page shows bookings by day, with search and filters. It has live counts and one-tap check-in (tap again to undo). Upcoming meetings get a "Now" tag, and phone numbers are tap-to-call. It refreshes every 30 seconds, so several people can check guests in at once. Declined and Cancelled requests are hidden.

Anyone with the link can see guest details. If it gets shared too widely, use **Reservations → Reset check-in link** to replace it.

## Keep in sync

`DATES`, `SPACES`, and the slot times appear in both `Code.gs` and `index.html`. If you change one, change the other.

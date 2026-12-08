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

This snippet makes the iframe span the full browser width, even inside a narrower Avada container. It also resizes the iframe to fit the form.

```html
<div id="jpm-reserve-wrap">
  <iframe id="jpm-reserve"
    src="https://norcal-ccg.github.io/JPMHealthcareConference/"
    title="Reserve your space at the J.P. Morgan Healthcare Conference"
    style="display:block;width:100vw;max-width:none;border:0;height:1600px;margin-left:calc(50% - 50vw)"></iframe>
</div>
<script>
(function () {
  var f = document.getElementById('jpm-reserve');
  var wrap = document.getElementById('jpm-reserve-wrap');
  // Full bleed: match the viewport width (minus scrollbar) and line up with the left edge
  function bleed() {
    var w = document.documentElement.clientWidth;
    f.style.width = w + 'px';
    f.style.marginLeft = (-wrap.getBoundingClientRect().left) + 'px';
  }
  bleed();
  window.addEventListener('resize', bleed);
  window.addEventListener('load', bleed);
  // Tell the form how tall the visitor's screen is (keeps the photo lightbox on screen)
  function sendViewport() {
    f.contentWindow.postMessage({ type: 'jpm-parent-viewport', height: window.innerHeight }, 'https://norcal-ccg.github.io');
  }
  f.addEventListener('load', sendViewport);
  window.addEventListener('resize', sendViewport);
  window.addEventListener('message', function (e) {
    if (e.origin !== 'https://norcal-ccg.github.io' || !e.data) return;
    if (e.data.type === 'jpm-reserve-height') f.style.height = e.data.height + 'px';
    if (e.data.type === 'jpm-reserve-scroll') f.scrollIntoView({ behavior: 'smooth', block: 'start' });
    if (e.data.type === 'jpm-reserve-need-viewport') sendViewport();
  });
})();
</script>
```

Tips:
- Put the Code Block in a container with **no top padding** so the hero sits right under the site header.
- If the Avada container itself is set to **100% Width** (Container settings → Design → Interior Content Width, which needs the 100% Width page template), the snippet still works. It just has nothing extra to stretch.
- Add `?bare` to the iframe address to drop the hero and footer and show only the form card.

## How the booking rules work

- A guest can pick up to 2 slots, and they must be back to back. The form enforces this, and the script checks it again on the server.
- Slots held by a request marked **Pending** or **Confirmed** show as striped "Booked" for everyone. The form refreshes availability every 60 seconds.
- If two people submit the same slot at the same moment, the script handles them one at a time (`LockService`). The second person gets a "someone just requested that time" message, and their slot grid updates.
- Change a row's Status to **Declined** or **Cancelled** to free its slots.
- To block time by hand (VIP, setup, cleaning), add a row with Status, Space, Date, and Slots. Slots look like `10:00, 10:30`. Space and Date must match the labels exactly.
- To send a confirmation, click a row, then choose **Reservations → Send confirmation for selected row**. You'll see a preview of the brief's email template first. Sending marks the row Confirmed and adds a timestamp.
- The RSVP # column numbers requests in the order they arrive. Use it to track the first 100 for the amenity credit.

## Settings tab (no code needed)

`setup` creates a **Settings** tab with two things:

- **Auto-confirm new requests** (checkbox, off by default).
  - Off: requests come in as Pending, and the team sends confirmations from the Reservations menu.
  - On: requests start as Confirmed and the confirmation email goes out right away. The form's fine print and thank-you screen change to match automatically.
  - You can switch this from the Settings tab or from the check-in page.
- **Team emails** (from row 5 down, one per row, capitalization doesn't matter). Only these people can sign in to the check-in page. It starts with the addresses in `NOTIFY_EMAILS`. Add Zoë here when you're ready. Removing someone signs them out right away.

## Team view and day-of check-in

The check-in page is `Checkin.html` in the GitHub repo:
https://norcal-ccg.github.io/JPMHealthcareConference/Checkin
It talks to the same Apps Script web app as the form. Apps Script doesn't need its own `Checkin` HTML file, so delete it there if you added one.

**Signing in:** a team member enters their email and gets a 6-digit code by email. The code works for 10 minutes and allows 5 tries. After that they stay signed in on that device for 7 days (`LOGIN_DAYS`). Only emails on the Settings tab get a code. Anyone else sees the same "a code is on its way" message, but no email is sent. Each address can request one code per minute. Removing someone from the Settings list signs them out right away. **Reservations → Sign everyone out of check-in** ends every session.

**On the page (team portal):** both days are stacked, today first on an event day, and any row whose date can't be read shows under "Other." Counts include how many requests need review. Each booking has actions:
- **Pending:** Approve (with or without the confirmation email), or Decline (with or without a polite decline email)
- **Confirmed:** Send/resend the confirmation, or Cancel the booking (with or without an email)
- **Declined/Cancelled:** Restore to Pending. This is blocked if someone else has since booked that time.

Every action asks for a second tap first, and the sheet records who did what in the **Reviewed by** column. Filters: Needs review, Meeting rooms, Lounge, Not checked in, and Declined/cancelled. **Download CSV** saves every booking with contact details, opens in Excel, and includes declined and cancelled rows. Check-in, the auto-confirm switch and 30-second refresh work as before.

## Privacy statement

The form has a collapsible "Privacy and cookies" section under the fine print. It links to the Healthpeak Privacy Policy and the CBRE Global Privacy and Cookie Notice, and it names Zoë as the contact for data requests. It's boilerplate, so have Healthpeak or CBRE legal or marketing review it before launch. You'll find it in `index.html` under `class="privacy"`.

## Keep in sync

`DATES`, `SPACES`, and the slot times appear in both `Code.gs` and `index.html`. If you change one, change the other.

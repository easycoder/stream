# 2026-12-14

## 14:32

I'm trying to upload  document from my desktop. I get an error message:
Internal Server Error
The server encountered an internal error or misconfiguration and was unable to complete your request.

Please contact the server administrator at webmaster@stream.eclecity.net to inform them of the time this error occurred, and the actions you performed just before this error.

More information about this error may be available in the server error log.

Can you help me discover what is causing this?

The file in question is /home/graham/Desktop/261211 Business Cards.pdf

**Assistant**

The PDF isn't the problem — the hosting firewall is blocking the upload because the app generated a filename containing `--`. The server error log on DreamHost shows ModSecurity rule **942100** (OWASP CRS SQL-injection, libinjection) matched both `name` and `filename` as `261211--Business-cards` on your POSTs, and rule **949110** then blocked the request with HTTP 418. The 418 body is the "Internal Server Error" page you saw.

I reproduced it: a filename with `--` gets 418; the same filename with a single hyphen reaches PHP (200 "Not authenticated"). I checked [261211 Business Cards.pdf](</home/graham/Desktop/261211 Business Cards.pdf>): it is a normal one-page PDF and its own name has no `--`; the blocked name came from the form's Filename field.

Why the app generated it: in `BuildUploadFileName`, the Time block was a multi-statement `if` without `begin`/`end`. Only the first statement was conditional, so the line appending `-HHMM` ran even when Time was empty. Date `2026-12-11` + empty time gave `261211-`, and joining the name added another `-`, producing `261211--Business-cards`. An expense row has no time, which is why it hits this.

**Immediate workaround:** on the upload page, edit the **Filename** field to remove the double hyphen — e.g. `261211-Business-cards` — then click Upload. I've verified this against the live endpoint. No deploy is needed for that.

I've fixed the generator in [admin-main.allspeak](admin-main.allspeak#L3206-L3260): the multi-statement arms now use `begin`/`end`, the name is trimmed and repeated spaces collapse, and `MakeSlug` applies the same cleaning. It compiles under the runtime and `asdoc-check.py` is clean. [DIFF.md](DIFF.md) has the deploy instruction: run `./deploy.sh`, then reopen the upload page; the new prefilled name will be `261211-Business-cards`.

## 14:52

I didn't realise it had a double space, so it was a fortuitous test.
Can you remove the time field from the Expense input dialog. It can always be left blank.

**Assistant**

Done — the **Time** row is now hidden for **expense** in the booking modal; **service** and **slideshow** still show it.

I added the row id in [admin.json](admin.json#L542), bound a `TimeRow` symbol in [admin-main.allspeak](admin-main.allspeak#L102), and updated the three kind selectors — the Expense selector now hides it ([admin-main.allspeak](admin-main.allspeak#L1566)).

The name cleaner from the previous change already collapses repeated spaces, so the double space that helped trip this now becomes a single hyphen as well.

Deploy with `./deploy.sh`, then reload the admin page (also noted in [DIFF.md](DIFF.md)). The field is hidden rather than deleted: existing expense records keep whatever time they already have, while a new expense leaves it blank.

## 15:10

I'm adding some expenses rows. Many of these are Amazon products, for which a link to an invoice PDF is available. I would like to put these URLs into the Document field, so I can click the arrow to the left of the field and have it display the page. But this currently causes an error message from Amazon, whereas pasting the link into the browser shows the invoice. Is this a feature we haven't yet implemented?

The message from Amazon is
Amazon.co.uk
We're sorry
An error occurred when we tried to process your request.
We're working on the problem and expect to resolve it shortly. Please note that if you were trying to place an order, it will not have been processed at this time. Please try again later.

We apologise for the inconvenience.

* Click here to return to the Amazon.co.uk home page

The link inquestion is 
https://www.amazon.co.uk/documents/download/e6d316c1-c048-4655-a103-757f2358b316/invoice.pdf

**Assistant**

Not a missing feature — the arrow was a button whose handler called `location`, so it navigated the admin tab and sent the admin page as `Referer`. Pasting the URL into the address bar sends no referrer, which is the one meaningful difference. Amazon's invoice endpoint is very likely rejecting that external referrer.

I've made the arrow a real link (`target="_blank"`, `rel="noopener noreferrer"`). It opens the invoice in a new tab, sends no referrer, and leaves the admin tab open. Its href follows the Document field. The link has to stay clickable — a disabled link misses the first click after a paste, because the blur that fires the change event only happens on mousedown — so a one-line inline `onclick` guard refuses only the empty-field case. I removed the AllSpeak click handler because it returns `false` and would cancel the link's default action. The runtime gap is noted in [REQUESTS.md](REQUESTS.md).

I tested the mechanics in a headless browser: the first click after pasting opens the new tab, the request has no `Referer`, clicking with an empty field opens nothing, and the admin tab stays. I couldn't test Amazon itself, because that needs your signed-in session.

Deploy with `./deploy.sh` and reload the admin page. The changes are in [admin.json](admin.json#L1400) and [admin-main.allspeak](admin-main.allspeak#L3292); [DIFF.md](DIFF.md) has the deploy note.

If Amazon still shows the error after that, the remaining difference from a pasted link is the browser's `Sec-Fetch-Site: cross-site` header, which a link cannot remove; then the reliable path is still to paste the URL. It also can't be embedded in the admin page — Amazon sends `X-Frame-Options: SAMEORIGIN`.

## 15:32

I still get the error. The answer may be to paste the document and upload it (where  it remains in my safe keeping). Can this be automated given a URL ending in .pdf?

**Assistant**

Not automatically for these Amazon URLs. The `.pdf` ending isn't the gate — the Amazon session is. From the server itself, an unauthenticated request to that exact URL returns `302 → /errors/400.html`, not the PDF (I checked). The server has no Amazon session, and the page can't do it either: a cross-origin fetch of the PDF is blocked by CORS, and a web page can't read a file out of your Downloads folder to upload it.

So the reliable path is the one you already have: paste the URL into the browser, save the PDF from the viewer, then use the **Upload** button beside the Document field (not the arrow). The app stores it under `data/YYYY/MM/DD/` and puts a local `/upload.php?path=...` URL in the Document field. That local URL is served by your own server, so it will display reliably.

The previous change removed the referrer; the remaining difference from a pasted address is the browser's `Sec-Fetch-Site: cross-site`, and that is the likely reason it still fails.

I can add a **Fetch from URL** option to the upload page for public PDFs — the server downloads, checks it's a PDF and a reasonable size, and saves it. It won't work for Amazon (no session), but it would automate supplier PDFs that don't need a login. Say if you want that.

## 15:35

I'll do it manually using a disposable filename I can reuse each time

**Assistant**

Fine. Reusing a local download name like `invoice.pdf` is harmless — you overwrite it on your desktop and upload it straight away. In the upload form, the **Filename** field is independently editable; the date you enter selects the server folder, so the same name on different dates is safe. The server appends the original `.pdf` extension, so you can leave it off.

Within one date folder, the same name overwrites the earlier file, and any booking still pointing at that `/upload.php?path=...` URL would then show the newer PDF. If you might have two documents on one date, keep the names distinct (or use the prefilled name). I can make the server append a suffix instead of overwriting if you'd rather.

## 16:27

When I create a new expense, I fill in the details then go to the Data tab and upload an invoice document. A panel with "Upload complete" appears and gives me the options Copy URL, View file and Back to admin. Intuitively, the last of these should return me to the form, but it takes me back to the main spreadsheet page without giving me the option to save. Can you correct this.

**Assistant**

Found it — the Upload button was opening the upload page in the same tab, so the booking form was already gone by the time Back to admin ran. The function's own doc said it should open in a new tab; the code used `location` instead.

I've changed it to `location new`, and made the upload page's Back to admin and Cancel close that upload tab and focus the original form tab. Your unsaved expense details stay in the original tab; the upload page writes the URL to localStorage and the original tab's watcher fills the Document field. I tested the new-tab opening and the close path in a headless browser: the form stayed put and Back to admin closed the upload tab.

Deploy with `./deploy.sh` and reload the admin page. The changes are in [admin-main.allspeak](admin-main.allspeak#L3186) and [upload.php](upload.php#L133); [DIFF.md](DIFF.md) has the note.

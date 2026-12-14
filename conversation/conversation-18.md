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

# 2026-12-15

## 20:43

There's a small error on the main sheet. I've just added my first booking for 2027 but the title above the month list still reads 2026.

**Assistant**

Fixed. The month heading was taking its year from the financial year's opening year (`2026-27` → `2026`), so January–March bookings were labelled with the previous calendar year. It now rolls the year forward for months 01–03, so a 2027 booking shows **January 2027** while April–December labels are unchanged.

Changed [admin-main.allspeak](admin-main.allspeak#L1122) (and the same logic in [account-main.allspeak](account-main.allspeak#L649)). Doc-block hashes refreshed; I checked the label logic in the AllSpeak runtime (`January 2027`, `April 2026`).

Deploy with `./deploy.sh`, then reload the admin page — [DIFF.md](DIFF.md) notes it.

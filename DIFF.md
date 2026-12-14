# What changed

**Deploy** (`./deploy.sh`), then reload the admin page.

- The **Time** row is now hidden for an **expense** in the booking modal; it stays on service and slideshow. `admin.json` gives the row an id and `admin-main.allspeak` binds it, so `SelectKindExpense` can hide it and the other two kinds restore it.
- Still pending from the previous change: the upload filename builder trims the name and collapses a double space as well as the stray time hyphen, so it no longer produces `--` (the host firewall read it as an SQL comment and returned a 500-style page); the prefilled name is now `261211-Business-cards`.

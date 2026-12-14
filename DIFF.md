# What changed

**Deploy** (`./deploy.sh`), then reload the admin page.

- The **Upload** button beside the Document field now opens the upload page in a new tab, so the booking form and its unsaved fields stay open in the original tab. The upload page's **Back to admin** (and **Cancel**) close that tab and return to the form; the original tab's watcher picks up the uploaded URL.
- Amazon invoice URLs still take the manual path: save the PDF from the browser, then upload the saved file.

# 2026-12-16

## 16:26

There''s a minor inconvenience with the 'Stream' button in the PWA, on desktop and probably on mobile too. When the stream opens its URL isn't visible so it can cannot be copied; neither can it be closed without exiting the PWA. Is it possible to display the URL somewhere on that screen and also provide Copy and Return buttons?

**Assistant**

Added a bar at the bottom of the stream viewer that appears only when the viewer is running in the installed app (`display-mode: standalone`); public browser viewers see the page unchanged. It displays the full stream URL in a read-only field, with **Copy** and **Return** buttons. Copy copies the address (and leaves it selected as a fallback); Return goes back to the admin page the stream was opened from.

Changes: [stream.json](stream.json#L17) adds the bar; [stream-main.allspeak](stream-main.allspeak#L76) fills the URL and wires the buttons; [stream.html](stream.html#L6) reveals the bar only in standalone mode. Doc-block hashes refreshed.

Verified in a real app window: the bar is hidden in a normal browser, visible in standalone, Copy put the exact URL on the clipboard, and Return went back to the previous page. Deploy with `./deploy.sh`, then open the stream from the installed app.

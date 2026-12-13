# local-ticket-manager

Open `ticket-tracker.html` in a browser to manage tickets locally.

## Where tickets are saved

Tickets are stored inside `ticket-tracker.html` itself, in the `<script id="ticket-data">` block.
Saving or deleting a ticket rewrites that block in the file.

- **Chrome / Edge:** on the first save after opening the page, pick `ticket-tracker.html` in the file dialog and allow editing. Later saves in the same session write to it directly.
- **Other browsers:** they can't write files, so each save downloads an updated `ticket-tracker.html`. Replace the old file with it.

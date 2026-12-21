# SignalMapper Privacy Policy

Effective date: December 21, 2026
Contact: info@sendprobe.com

SignalMapper is an Android app that records your phone's cellular signal (strength, quality, band, cell and network)
together with your location, and shows the results on a map on your phone.

## What stays on your phone

Everything SignalMapper records is stored only on your phone unless you turn on contributing (below). This includes
your full location history, your sessions and any files you export. Exported files go only where you send them with
Android's share menu.

## Contributing (off by default)

You can choose to share readings to help build public statistics about cellular coverage. This is off unless you turn it on in
Settings and agree on the consent screen, and you can turn it off at any time.

When contributing is on, the app uploads:

- Signal readings: strength, quality, band, cell ID and network type, with the time of each reading.
- The mobile network each reading was on and your SIM's home network (for example, Verizon).
- Where each reading was taken, rounded to about 11 m, with your speed and direction of travel, and whether the
  location came from a simulated (mock) source.
- Your phone model, Android version and app version.
- A random install ID that changes every 30 days.
- A separate random contributor ID that stays the same when the install ID changes, so we can delete everything you
  uploaded and count you only once when deciding whether an area has
  enough contributors to publish. It is a pseudonym, not your name.

The app never uploads:

- Your name, phone number, email, IMEI, SIM serial or advertising ID.
- Readings near places where you stay for a long time, such as home or work, or near private places you add.
- The start and end of each trip.

This filtering happens on your phone before anything is queued for upload. Readings recorded before you turned
contributing on are only shared if you choose that on the consent screen.

Shared data is minimized and de-identified, not anonymous: a few trips can still point to a person.

## How shared data is used

Uploaded readings are combined with other contributors' readings into coverage statistics for map areas (hexagons
roughly 130 m to 2.5 km across). These area statistics are available to anyone through our server. Individual readings and
trips are not published. We do not sell data, show ads or use the data to profile you.

## How long it is kept

Uploaded readings are kept for up to 90 days. The area statistics built from them are kept longer and do not contain
individual readings.

## Stopping and deletion

Turn off contributing in Settings at any time. Stopping removes anything still waiting to upload.

To delete what you have already uploaded, use **Settings > Delete uploaded data**. It asks our server to delete every
reading uploaded from your phone under any of its install IDs, and to recalculate the coverage statistics without them before
it answers. To make this possible across the 30-day install ID changes, while contributing is on your phone tells our
server its contributor ID when it checks in, and the server keeps a link from each install ID to that contributor ID
for 90 days after that install last checked in (longer only while readings uploaded under it still exist). If you have
turned contributing off, your phone sends the contributor ID once, only when you press the delete button, so the server
can find your earlier uploads; that request is deleted together with them. The link is
used only for deletion and for that count; it is deleted together with your readings. Backups made by our
hosting provider may keep deleted data for a short time until they expire.

If you cannot use the app, email info@sendprobe.com with the install ID shown in Settings (the first 8 characters are
enough) and we delete the readings uploaded under that ID.

## Other services the app uses

- **Map tiles:** the map downloads images from OpenStreetMap's tile servers, which receive your IP address and the map
  area you are viewing. See the OpenStreetMap Foundation privacy policy: https://osmfoundation.org/wiki/Privacy_Policy
- **Play Integrity:** when you contribute, the app asks Google Play for an integrity check (that it is the genuine app on a genuine device) and sends the result to our server, which asks Google to verify it. The check carries a random install ID and the app version, not your name or location. See Google's privacy policy: https://policies.google.com/privacy
- **Location:** the app uses Google Play services to get your location. Google's handling of that data is covered by
  Google's privacy policy: https://policies.google.com/privacy

## Security

Uploads use encrypted connections (HTTPS).

## Children

SignalMapper is not directed at children under 13.

## Changes

If this policy changes what is shared, the app asks for your agreement again before uploading anything more.

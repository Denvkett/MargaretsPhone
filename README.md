# MargaretsPhone

A simple phone home screen for Margaret, 82, who wants to reach her family without worrying she'll press the wrong thing.

Open `index.html` in any browser (or on a phone) to try it.

## The one task made easier: calling family

From the home screen it takes just **two taps** to call: tap **Call Family**, then tap a face. A big confirmation screen ("Call Sarah? Yes / No, go back") catches accidental taps.

## Features

| Need | What Margaret sees |
|---|---|
| Call family | The biggest tile on the home screen. Each family member has a coloured circle, a name and how they're related. |
| See her calendar | Events grouped under Today / Tomorrow, with a **Read my day out loud** button |
| Read messages | Large message cards with **Read out loud** and **Call back** buttons |
| Share photos | Tap a picture, tap **Send to Family**, then confirm |

## Design choices for Margaret

- **Large text everywhere** (22–34 px) and high-contrast colours
- **Icons always have words**, so she never has to guess what one means
- **One colour per feature**: green for calls, purple for messages, orange for photos, blue for calendar
- **Confirm before anything happens**: calls and photo sends ask first, and "No, go back" is just as big as "Yes"
- **Protection against accidental taps**: taps made within half a second of a screen change are ignored
- **A Home button at the bottom of every screen**, so she can always get back

## Next steps

- Let a family member edit contacts, events and photos
- Connect to real calling (`tel:` links), messages and the photo library

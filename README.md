# 🌙 Islamic nikah invitation with RSVP and map

> **Islamic Nikah Wedding Invitation with RSVP and Map – Free HTML Template**. An elegant Islamic nikah and wedding invitation website with Bismillah, gold geometric patterns, a Quran verse, a countdown, event details, map directions, RSVP and add-to-calendar. Free one-file HTML template.

Emerald and gold with a geometric star pattern, Bismillah at the top and Quran 30:21. It has a live countdown, event details, the schedule, a map with directions, an RSVP form and Add to calendar. Works for a nikah, walima or engagement.

**Live demo:** https://ziadelhabashy.github.io/nikah-invitation-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the **EDIT THIS** block near the bottom, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block:

```js
const CONFIG = {
  PARTNER_1: 'First Name',
  PARTNER_2: 'First Name',

  LEAD: 'بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ',   // Bismillah (or any line you like)
  ANNOUNCE: 'request the honour of your presence at their Nikah',   // or: '... at their Walima'
  DATE: '2027-06-12T18:00',          // year-month-day T hour:minute, local time of the event
  TIMEZONE: '',                       // optional, e.g. 'Africa/Cairo' (used by Add to calendar)
  DURATION_HOURS: 5,                  // how long the event lasts (for the calendar)
  CITY_LINE: '[Venue name] · [City]',
  COUNTDOWN_DONE: 'Today is the day',

  STORY_TITLE: 'Love and mercy',
  STORY: [
    'وَمِنْ آيَاتِهِ أَنْ خَلَقَ لَكُم مِّنْ أَنفُسِكُمْ أَزْوَاجًا لِّتَسْكُنُوا إِلَيْهَا وَجَعَلَ بَيْنَكُم مَّوَدَّةً وَرَحْمَةً ۚ إِنَّ فِي ذَٰلِكَ لَآيَاتٍ لِّقَوْمٍ يَتَفَكَّرُونَ',
    'And of His signs is that He created for you from yourselves mates that you may find tranquillity in them; and He placed between you affection and mercy. Indeed in that are signs for a people who give thought.',
    'Surah Ar-Rum 30:21 (Sahih International translation)'
  ],                                   // leave empty [] to hide this part

  DETAILS_TITLE: 'The details',
  DETAILS_SUB: '[Dress code, e.g. Formal attire]',
  EVENTS: [
    { title: 'Ceremony',  time: '6:00 PM', place: '[Ceremony place]',  note: '[Short note]' },
    { title: 'Reception', time: '8:00 PM', place: '[Reception place]', note: '[Short note]' }
  ],

  SCHEDULE_TITLE: 'The evening',
  SCHEDULE: [
    ['6:00 PM', '[Guests arrive]'],
    ['6:30 PM', '[Ceremony]'],
    ['8:00 PM', '[Dinner]'],
    ['9:30 PM', '[Dancing]']
  ],                                   // leave empty [] to hide this part

  MAP_TITLE: 'Finding us',
  ADDRESS: '[Full address of the venue]',
  MAP_QUERY: 'Cairo Tower, Cairo',     // what to search on the map (venue name + city works best)
  SHOW_LIVE_MAP: true,                 // show a real map when the page is online (else a drawn map)

  RSVP_DEADLINE: 'Kindly reply by [date]',
  YES_TEXT: 'Joyfully accepts',
  NO_TEXT: 'Regretfully declines',
  MAX_GUESTS: 4,
  THANKS_YES: 'Thank you, {{NAME}}! We can\'t wait to celebrate with you.',
  THANKS_NO: 'Thank you for letting us know, {{NAME}}. You will be missed.',

  // Where replies go (all optional; you can use one, both or neither):
  WHATSAPP_NUMBER: '',                 // your number with country code, digits only, e.g. '201001234567'
  NTFY_TOPIC: '',                      // your ntfy.sh topic to get each reply as a phone notification

  FOOTER_DUA: 'بَارَكَ اللَّهُ لَكَ وَبَارَكَ عَلَيْكَ وَجَمَعَ بَيْنَكُمَا فِي خَيْرٍ',   // the wedding dua ('' to hide)
  FOOTER_DUA_TR: 'Barakallahu laka wa baraka alayka wa jamaa baynakuma fi khayr',
  FOOTER_DUA_EN: 'May Allah bless you, and shower His blessings upon you, and join you together in goodness.',
  FOOTER_LINE: 'With love'
};
```

- **Replies (RSVP):** put your WhatsApp number in `WHATSAPP_NUMBER` (country code, digits only, like `201001234567`) and guests get a button that sends their answer to you on WhatsApp. Or put a topic name in `NTFY_TOPIC` and install the free [ntfy](https://ntfy.sh) app to get every reply as a phone notification. Without these, guests only see a thank-you message.
- **Map:** set `MAP_QUERY` to the venue name and city. The real Google map shows once the page is online, and the Get directions button opens Google Maps.
- Any list (story, schedule) can be emptied (`[]`) to hide that part.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers, and respects "reduce motion" settings.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## Keywords

nikah invitation, islamic wedding invitation, muslim wedding website, walima invitation, arabic wedding card, bismillah wedding invite, rsvp page, html template

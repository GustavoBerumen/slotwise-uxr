# Slotwise prototypes for UX research

Three versions of the same scheduling page, built to study one question: **what should a booking page do when the time someone wants is missing?** Slotwise is an original prototype. Host settings on the left drive a live booking page on the right, so you can see how each rule changes what an invitee sees.

**[Try all three versions](https://gustavoberumen.github.io/slotwise-uxr/)**

> **Research tool only.** Slotwise is not a real booking service and is not meant for real users. The host's busy calendar is made-up sample data. Nothing you enter is sent anywhere or saved, and bookings reset when you reload the page.

| Version | What changes | Try it | Code |
| --- | --- | --- | --- |
| A | Explains why days are greyed out ("Host is busy", "Too soon") | [Open version A](https://gustavoberumen.github.io/slotwise-uxr/version-a.html) | [version-a.html](version-a.html) |
| B | A closed day offers the next free time instead | [Open version B](https://gustavoberumen.github.io/slotwise-uxr/version-b.html) | [version-b.html](version-b.html) |
| C | A list of times by day, with no calendar | [Open version C](https://gustavoberumen.github.io/slotwise-uxr/version-c.html) | [version-c.html](version-c.html) |

![The three versions side by side](assets/comparison-a-b-c.webp)

## Try this in each version

1. Book a 30-minute meeting on the earliest day you can, then try to book one on a day that has no free times.
2. In the host settings, raise **Minimum notice** or lower **Max per day**, and watch what the booking page does with the days that close.
3. Change the **Time zone** on the booking page and check that the times still make sense.

Each page also lists the research questions that version is meant to answer.

## How it works

- Each version is one self-contained HTML file. The only outside request is for Google Fonts, and the pages fall back to system fonts without it.
- The three files are identical except for one line, `const VARIANT = 'A' | 'B' | 'C'`.
- To run offline, download the repository ZIP and open `index.html` or any `version-*.html` file in a browser.

## Limits

This hosted copy is for trying the prototypes yourself. It has no backend, so it can't collect results from remote participants. For a study, run moderated sessions and take notes, or add your own way to record results.

## Background

Slotwise was built as part of testing how useful [REA (Reverse Engineer Anything)](https://rea.tools/) is for UX research. The versions vary only in how the booking page handles missing times.

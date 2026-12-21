# Blind Tasting App 🍷 - by !!G

A simple way to run blind tastings from your phone: wine, coffee, spirits, chocolate, or anything you want to rate as a group.
**Live App:** [https://tasting.hallofmirth.us](https://tasting.hallofmirth.us)

> **New version, December 2026.** It's much simpler: guests don't sign in at all, everyone sees the reveal at the same moment, and ratings save themselves. The instructions below are for the new app. The code in this repository is the original version (see [About this repository](#about-this-repository)).

## How to Use

### 1. Host: start a tasting

1. Go to [tasting.hallofmirth.us](https://tasting.hallofmirth.us) and tap **Host a tasting**.
2. Enter your email, then type the 6-digit code we email you. (Only the host signs in.)
3. Tap **New tasting**: give it a name, choose the number of items (up to 30), and leave **I'm tasting too** on if you're rating as well.
4. Tap **Create and get the code**. You'll see a big 4-letter code and a QR code. Show them around the table, or tap **Share the join link**.
5. Watch people join and their progress live ("Dana 3/6"). Nobody's scores are shown, not even to you.
6. Add the real names of the items any time under **Reveal names**. Guests can't see them until the reveal.

### 2. Tasters: join and rate

1. Scan the QR code, or go to [tasting.hallofmirth.us](https://tasting.hallofmirth.us) and type the code.
2. Type your first name and tap **Join**. No account, no password, no email.
3. Rate each item from ½ to 5 stars (tap or slide across the stars) and add notes if you like. Only you can see your scores and notes.
4. Swipe or tap **Next →** to move between items. The grid of numbers shows what you've rated, and you can change anything until the reveal.
5. Everything saves automatically, even if your signal drops. **Copy my notes** copies them at any time.

### 3. The reveal

1. When everyone's done, the host taps **Close & reveal** (hosts who are tasting too can get there from **Host controls**).
2. Every phone switches to the results at the same moment: items ranked by average, with 🏆 for the winner, and your own score beside each one.
3. Tap **Share results and my notes** to save them to your notes app or send them to the group, or **Copy as text**.
4. The host keeps the results under **Your tastings** and can **Download CSV**.

---

## FAQ

### Do guests need an account?

> No. Guests just type a first name. Only the host signs in, with a code sent by email.

### Are my ratings private?

> Your scores and notes are visible only to you. The host sees how many items each person has rated, never their scores. At the reveal, everyone sees the averages.

### Can the host peek at the results early?

> No. Nobody, host included, sees any results or averages until the tasting is closed.

### What if my phone loses signal?

> Your ratings are saved on your phone and sent as soon as you're back online.

### How long are results kept?

> Guests can see the results at the tasting link for 30 days; after that, names, scores and notes are deleted. Use Share or Copy to keep yours. The host keeps the per-item results.

### Can I use the app for coffee, spirits, or other things?

> Yes. Just name your tasting accordingly.

### Will this work on mobile?

> It's built for phones. The screen stays on while you're rating, and you can add it to your home screen.

---

## About this repository

This repository holds the **original version (v1)** of Blind Tasting, built with React, Material UI and Firebase. It served tasting.hallofmirth.us until December 2026, when the new version took over.

- v1 is still reachable, read-only, at [blind-tasting-app.web.app](https://blind-tasting-app.web.app) until about January 2027. After that its data will be deleted and this repository archived.
- The new version is a rewrite (React, Supabase and Cloudflare Pages) and lives in a separate repository.

To run v1 locally: clone the repo, add your own Firebase config, and run `npm install && npm start`.

---

## License

MIT License. See LICENSE file.


**Cheers and happy tasting! 🍷**

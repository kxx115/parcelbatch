# ParcelBatch — GenHacks submission draft (ready to paste)

Deadline (official Devpost page, checked 2026-12-26 evening): **2026-12-26 17:00 ET = 2026-12-27 06:00 CST**. Late submissions are not judged.
Track: **Healthcare & Environmental** (fallback: Open)
Prizes: CAD 1,050 total (1st CAD 500 / 2nd 200 / 3rd 150 / track CAD 50)

## Tagline
One trip, every parcel: batch campus parcel pickups into a single optimized walking route.

## What it does
Students often make 3–5 separate trips to different campus parcel lockers. ParcelBatch collects every waiting parcel, flags urgent pickups (deadline ≤ 3 hours), and plans one walking route from the dorm through all pickup points and back. It shows total distance, the ordered stop list, and how much distance, time and CO₂ is saved versus making each pickup as a separate trip.

## How we built it
A single self-contained web app (HTML/CSS/JavaScript, no build step). Routing uses deadline-aware ordering for urgent parcels, nearest-neighbour construction for the rest, then 2-opt improvement to remove route crossings. The campus map is rendered as inline SVG and redraws the optimized route live.

## Challenges
Balancing urgency against distance: the shortest route is useless if a locker deadline expires, so urgent parcels are sequenced by deadline before distance optimization runs on the remainder.

## Accomplishments
A working route optimizer with live map, savings estimate (km / minutes / g CO₂), and add-your-own-parcel flow — all in one file that runs offline.

## What we learned
Small logistics decisions compound: batching four pickups in our sample campus cuts total travel by more than half.

## What's next
Real locker locations from campus maps, group batching with dorm-mates, and push reminders before deadlines.

## Built with
HTML, CSS, JavaScript, SVG. AI assistance was used during development and is credited here as required.

## Still needed before submitting (main chat, ~15 min)
1. Public GitHub repo with index.html + this README text.
2. Demo video ≤3 min on YouTube/Vimeo (embedding on): open index.html, add a parcel, click "Plan one trip", read the savings line. Screen-record + voiceover or captions.
3. Devpost project page: paste sections above, choose Healthcare & Environmental, add repo + video links, submit before 06:00 CST.

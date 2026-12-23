# For Gungun — Interactive Birthday Website

A mobile-first, full-screen, love-themed interactive birthday website built as a single self-contained `index.html` file (HTML, CSS, vanilla JavaScript — zero backend).

## Highlights (13 Chapters)
1. **K-Drama Opening Title Card** & **Secret Door Lock Screen** (with hint & bypass)
2. **Countdown** to midnight on **25 December 2026** (auto-unlocks once passed)
3. **Velvet Gift Box** with heart confetti burst
4. **Happy Birthday Hero** with 3-photo Polaroid scrapbook collage, *Little Things* (brushing before bed, K-dramas, Nusrat & Lata), and poppable compliment balloons
5. **Photo Gallery & Live Memory Film** with swipeable Polaroids, fullscreen lightbox, and auto-playing video reel
6. **Our Story** with live *Since Knowing You* counter & romantic timeline
7. **Things I Love** with 8 3D flip cards & **Glowing Note Jar**
8. **Birthday Cake** with mic blow detection + tap fallback, fireworks & **Secret Wish Sky Lantern**
9. **Rose-Gold Scratch Card** revealing a cozy birthday promise
10. **“Open When…”** wax-sealed letters (*sad*, *bored*, *missing me*)
11. **Typewriter Love Letter** & **Hold to Feel My Heart** 3-second moment
12. **Our Date?** interactive invitation (she picks place, date, time & note → vintage Date Ticket with WhatsApp share)
13. **Final Surprise** with cute baby birthday video, bedtime brushing check-in Easter egg & replay

## Easy Customization
Edit the `CONFIG` object near the top of `<script>` in `index.html`:
- `name`, `myName`, `birthYear`, `metDateISO`
- `whatsappNumber` (e.g. `"919876543210"`) so the Date Ticket opens straight to your chat
- `backgroundSong` (defaults to `media/love-background-hook.mp3`, seamless romantic chorus loop)
- `lockScreen`, `littleThings`, `balloonCompliments`, `photos`, `timeline`, `thingsILove`, `jarNotes`, `scratchCard`, `openWhen`, `datePlaces`, `favouriteMemory`, `psNote`

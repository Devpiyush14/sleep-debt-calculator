# Neendh Udhaar (Sleep Debt Calculator)

## Maslow Level
**Physiological** — sleep is a base-tier bodily need (alongside food, water, warmth); this app turns "how much sleep am I not getting" into a felt, numeric deficit.

## Behavioral Science Principle
**Loss aversion + social comparison** (Jonah Berger's STEPPS: *Social Currency* + *Emotion*). Framing missed sleep as an accumulating **"debt"** — a loan you owe your own body, with a running total — hits harder than "you should sleep more," because debt is something people are wired to feel anxious about clearing. Layering a **percentile vs. other Indians** ("You're more sleep-broke than 78% of the country") turns a private health stat into a comparable, braggable/relatable social object — which is what makes people forward it.

## India-Specific Angle
- Late-night IPL/World Cup matches, WFH Slack pings past midnight, board-exam all-nighters, monsoon power cuts disrupting sleep, joint-family households with a crying baby down the hall, and the universal "sirf ek reel dekhta hoon" spiral at 1 AM.
- Copy is in Hinglish ("Neendh Udhaar", "Kitna sona baaki hai?") to feel native to family WhatsApp groups, not a Silicon Valley wellness app.
- The result card compares the user to a fictional-but-plausible "Average Indian Sleep Debt" so it reads as a national in-joke, not a personal medical judgment.

## Emotional Hook
Guilt + humor. Everyone half-knows they're sleep-deprived; seeing it as a scary, specific number ("You owe your body 34 hours — that's more than 4 full nights") is alarming enough to feel true, but the roast-style badge ("Certified Chai-Powered Zombie 🧟") keeps it light enough to laugh at and share rather than feel judged by.

## The Share Moment
After a 3-tap flow (average sleep hours → how many days it's been this way → pick your "reason" emoji), the app renders a single vertical card: a big red debt number, a zombie-to-well-rested badge, a one-line roast, and the national percentile comparison — styled to be screenshotted straight into a WhatsApp family/friends group with the caption energy of "guys I think I'm dying 💀".

## Flow (must finish in <60s)
1. Landing screen — headline + single CTA ("Calculate my Neendh Udhaar")
2. Screen 2 — slider: average hours slept per night (3–9h)
3. Screen 3 — slider: how many days/nights this has been going on (3–60)
4. Screen 4 — pick one reason emoji (📱 Reels / 🏏 Cricket / 📚 Exams / 💼 Work / 👶 Baby / 🌧️ Power cut)
5. Result card — debt hours, nights-lost equivalent, percentile vs. India, badge + roast line, "📸 Screenshot & bhejo apne group mein"

## Build
- Single static `index.html` (inline CSS + JS, zero dependencies, zero backend, zero storage)
- Mobile-first, large tap targets, sliders instead of typing, dark gradient background for a "card" aesthetic that looks good in a screenshot
- All math is deterministic client-side (recommended baseline = 8h/night)

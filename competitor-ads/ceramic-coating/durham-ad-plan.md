# Durham Region Ceramic Coating: Meta Ad Plan (v1)

Built from `analysis.md` (Canadian competitor research, 2026-12-02).
Placeholders in **[brackets]** need your real details. Nothing in the copy below claims a price, review count or guarantee you haven't confirmed.

---

## 1. What we know

| | |
|---|---|
| Area | Durham Region: Pickering, Ajax, Whitby, Oshawa, Courtice, Bowmanville/Clarington, Uxbridge, Port Perry |
| Products | Ceramic coating: **5-year** and **8-year** packages |
| Lead capture | Meta instant form, or landing page form |
| Footage on hand | Finished results, water beading |
| Timing | December: salt season plus holiday gifting |

---

## 2. Offer strategy

The research shows three things working in Canada:
- **A free extra beats a % discount.**
- **A visible price.**
- **Limited spots.**

No one in the sample offers financing, winter positioning or a specific guarantee. We use the proven structure and add a gap competitors leave open.

### Two-tier setup (always on)
- **5-Year Coating:** the entry offer. Shown as "from $[X]" so price shoppers raise their hand.
- **8-Year Coating:** the recommended upgrade. Make it the obvious choice by **including a free extra**, not by discounting it. Options: glass coating, wheel-face coating, interior fabric/leather protection, or a free 12-month check-up and top-up.

> Rule: never discount the 8-year. Add value to it. That protects your margin and makes the 5-year look like the "lesser" option.

### Test offers: pick 2 to start

| # | Offer | Why | Borrowed from / gap filled |
|---|---|---|---|
| A | **"Salt Season Spots"**: book an 8-year coating this month, get [free glass + wheel coating]. Limited to [10] cars in December. | Free extra plus real scarcity is the most-duplicated pattern in the research. A winter frame fits Durham (401/412/407 salt). | Agency template structure + winter gap |
| B | **Monthly price framing**: "8-year protection for about $[X]/month" (only if you offer financing or a payment split) | No competitor shows a monthly number. Makes $1k+ feel small. | Financing gap (0 of 62 ads) |
| C | **Beading guarantee**: "If water stops beading within [N] months, we re-coat free" (only if you're comfortable backing it) | No competitor makes a specific promise. Cuts risk for a first-time buyer. | Risk-reversal gap |
| D | **Holiday gift certificate** (Dec 1–24 only): "$[500] certificate, they get $[550]" or a coating certificate | ShineTek is running this right now. It catches gift buyers who aren't shopping for themselves. | Seasonal |

**My recommendation:** run **A** as the main offer now and **D** as a short December side campaign. Add **B** or **C** in January once you confirm you can back them.

---

## 3. Funnel

### Option 1: Meta instant form (start here)
Cheaper leads, faster volume. Use **"Higher intent"** form type (adds a review screen) to filter tire-kickers.

Form questions (keep to 4):
1. Vehicle year, make, model *(short answer)*
2. Which package interests you? *(5-Year / 8-Year / Not sure, help me choose)*
3. Paint condition *(New or like new / Some swirls or scratches / Needs correction / Not sure)*
4. When do you want it done? *(This month / Next 1–2 months / Just pricing for now)*
   Plus the auto-filled name, phone, email and postal code.

Intro screen headline: "Get your price in minutes". Thank-you screen: "We'll text you within [15 min] during business hours" + button to call.

### Option 2: Landing page form (add once leads flow)
Higher quality, lets you retarget visitors. Page outline:
1. Headline: "Ceramic Coating in Durham Region: 5 & 8-Year Protection"
2. A beading video as the hero, autoplay and muted
3. Package cards: 5-yr vs 8-yr, what's included, "from" price, 8-yr marked "Most popular + [free extra]"
4. A gallery of finished cars (your footage)
5. Reviews / Google rating [if you have them]
6. FAQ: winter care, how long it takes, washing after, warranty registration
7. The same 4-question form

Use the **Pixel + Conversions API** on the page and track `Lead` on submit.

### Speed to lead (biggest lever after the ad)
- Text every lead **within 5 minutes**: "Hi [name], it's [you] from [Shop]. Got your request for the [package] on your [vehicle]. Quick question: is it parked outside or in a garage?" A question gets a reply.
- Follow up on day 1, 3 and 7. Most competitor leads go cold because nobody calls back fast.

---

## 4. Campaign structure

```
CAMPAIGN: Leads, Advantage+ campaign budget
  Budget: $[30–50]/day to start (≈ $900–1,500/mo)
  AD SET: Durham Region + ~10–15 km radius (Pickering → Bowmanville, north to Uxbridge/Port Perry)
          Age 25–65+, broad (no interests), Advantage+ placements
          Optimize for: Leads (instant form) or Lead event (landing page)
  ADS: 6–8 distinct creatives to start (Section 5), add 3–4 new ones every 2–3 weeks
CAMPAIGN 2 (Dec 1–24 only): Gift certificate, $[10–15]/day
```

**Judging ads (local-business version):** you won't hit 50 conversions per ad. Use these rules instead:
- After about **$100–150 spend per ad**, pause any ad with no leads or a cost per lead over 2× your target.
- Shift budget toward ads whose leads actually **book**. Track bookings per ad in a simple sheet (lead name → ad name → booked Y/N → $).
- Refresh creative when frequency passes **~3.5**. Small local audiences fatigue fast.

Set **target cost per lead** once you know your close rate. Example: an 8-yr job at $[X], closing 1 in 4 leads, means you can afford up to ~[X × margin ÷ 4] per lead.

---

## 5. Creatives: first 8 (using your finished-result and beading footage)

Format: 9:16 video for Reels/Stories, 4:5 for Feed. Burn in captions and keep it 15–30 s. No logo or brand name in the first 2 seconds.

### C1: "Durham salt test" (beading, pain hook) · Video
- **0–2s, on screen:** "This car drives the 401 every day."
- **2–8s:** hose or pour on the coated hood; water sheets and beads off. *Text:* "Salt, slush, brine… it just rolls off."
- **8–18s:** slow pass of the gloss reflection. *Text:* "5 or 8 years of protection. One appointment."
- **18–25s:** *Text:* "[N] Salt Season spots left in December" → CTA
- **Primary text:** "If your car lives on the 401, 412 or 407 all winter, the salt isn't just ugly, it's eating your clear coat. A ceramic coating makes salt and slush slide off and turns a 20-minute wash into 5. We're booking [10] coatings for December with [free glass + wheel coating] on the 8-year package. Tap below for your price."
- **Headline:** "Salt-Proof Your Paint This Winter" · **CTA:** Get Quote
- *Why:* problem-first plus winter. No competitor leads with a Canadian-winter story.

### C2: "5-Year vs 8-Year" (price card) · Static, 4:5
- **Image:** split card. Left "5-YEAR, from $[X]". Right "8-YEAR, from $[Y] + FREE [extra], MOST POPULAR". One beading photo strip across the bottom.
- **Primary text:** "Two options, no guessing. 5-Year for daily drivers who want easy washes and real gloss. 8-Year for anyone keeping the car long-term, and it now includes [free extra]. Durham Region. Tap for an exact price on your vehicle."
- **Headline:** "Ceramic Coating from $[X]" · **CTA:** Get Quote
- *Why:* the LAB's price card ran 1,000+ days. A transparent price filters out bargain hunters.

### C3: "Finished car reveal" (city callout) · Video
- **0–2s:** close-up of a mirror-like panel. *Text:* "Whitby, this is a [year model] after its 8-year coating."
- **2–15s:** walkaround of the finished car, wheels, glass.
- **15–22s:** a beading clip. *Text:* "Rinse-and-go clean for the next 8 years."
- **Primary text:** "Fresh out of the bay. [Vehicle], paint prepped and 8-year ceramic coated. Durham drivers: if you want your car to look like this every time you wash it, tap for your quote."
- **Headline:** "Durham's Ceramic Coating Specialists" (only if true) or "Ceramic Coating in Durham Region" · **CTA:** Get Quote
- *Why:* car showcase plus a local callout. Make one version per town (Oshawa / Whitby / Ajax / Pickering / Bowmanville) so the ads differ.

### C4: "Wax vs ceramic" (contrast hook) · Video or static
- **On screen:** "Wax: 6 weeks. Ceramic: [5–8] years."
- Beading clip with the counter text "Still beading after [X months]" (only if you have footage of an older coating; if not, film a past customer's car).
- **Primary text:** "Waxing every couple of months adds up: time, product and a Saturday you'll never get back. One ceramic coating protects for [5 or 8] years. Here's what the water does on a coated car. Tap for your price."
- **Headline:** "Stop Waxing. Coat It Once." · **CTA:** Get Quote

### C5: "New car? Do this first" (audience callout) · Video
- **0–2s:** *Text:* "Just picked up a new car in Durham?"
- **2–12s:** finished new-car footage with beading. *Text:* "The dealer's 'protection package'? Ask what brand and how many years."
- **12–20s:** *Text:* "8-year ceramic, applied by us, at [price/value]."
- **Headline:** "Protect Your New Car Before Winter" · **CTA:** Get Quote

### C6: "Ask me anything" (owner on camera) · Video, selfie-style
- You on camera, 20 s: "The #1 question I get in Durham: do I need ceramic if I wash my car every week? Here's the honest answer…" Answer in 2–3 sentences, cut to beading footage, then "Tap below and I'll give you a price for your car."
- *Why:* nobody in the sample shows the owner talking. It builds trust and differs from the rest of your library.

### C7: "Holiday gift" (Campaign 2, Dec only) · Static
- **Image:** a gift-certificate mockup on a gleaming hood.
- **Primary text:** "Stuck on what to get the car person in your life? A [Shop] gift certificate. For December, spend $[500] and they get $[550] to use on detailing or ceramic coating. Message us and we'll have it ready the same day."
- **CTA:** Send Message *(DM works better than a form for gift buyers)*

### C8: "Spots left" (urgency refresh) · Static/Story
- Bold number card: "[4] December coating spots left · Durham Region". Update the number weekly.
- *Why:* scarcity copy runs at 7 of 22 competitors. A visible counter keeps it honest and fresh.

---

## 6. Hook bank (for new variations)

1. "This car drives the 401 every day. Watch the water." *(visual)*
2. "Salt season started. Your clear coat noticed." *(pain)*
3. "Wax lasts 6 weeks. This lasts 8 years." *(contrast)*
4. "Oshawa, this is what rinse-and-go looks like." *(city + visual)*
5. "Do you actually need ceramic coating? Honest answer." *(question / owner)*
6. "5-year or 8-year? Here's how to pick in 10 seconds." *(curiosity)*
7. "Your dealer quoted you for paint protection. Ask them this first." *(contrast / new car)*
8. "[N] coating spots left before Christmas." *(scarcity)*
9. "The wash that takes 5 minutes instead of 30." *(benefit)*
10. "What 8 years of protection looks like on day one." *(visual)*

---

## 7. Launch checklist

- [ ] Confirm prices for 5-yr and 8-yr (or "from" prices by vehicle size)
- [ ] Pick the free extra for the 8-yr (glass / wheels / interior / check-up)
- [ ] Decide on B (financing) and C (beading guarantee): yes or no
- [ ] Gift certificates available? (C7)
- [ ] Pixel + Conversions API connected; instant form built with the 4 questions
- [ ] Lead alerts to your phone + a 5-minute text-back routine (SMS templates can be written next)
- [ ] Footage: 3–4 beading clips, 3–4 finished-car walkarounds (vertical), 1 selfie video for C6
- [ ] Booking tracker sheet: lead → ad → booked → revenue

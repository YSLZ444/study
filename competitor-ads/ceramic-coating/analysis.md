# Canadian Ceramic Coating Services: Meta Ad Research

Collected 2026-12-02 from the public Meta Ad Library (country = Canada, active ads only).
Raw data: `ads.csv` (162 ads, every ad captured, with a `category` column).

---

## 1. Read this first: method and limits

- **"Winning" is a proxy.** The Ad Library shows no spend, reach or results for commercial ads. Ads are ranked here by **longevity** (still active after N days) and **duplication** (how many copies of the same creative an advertiser runs, plus Meta's "N ads use this creative" count, shown as `versions`). An advertiser who keeps paying for an ad for 6–12+ months is very likely getting customers from it, but that is an inference, not measured performance.
- **Rate limiting.** Meta rate-limited this server heavily (most requests returned "Rate limit exceeded"). Only the **first page (~30 results) of each search** could be loaded, and "load more" never worked. These loaded:
  - Keyword searches: `ceramic coating`, `ceramic coating special`, `ceramic coating detailing`
  - Advertiser ad lists: The LAB Mississauga, thelab.niagara, Brighter Day Detailing, Vice Car Styling & PPF, Triple Black, Tico Clean, Tint Express Canada, Dawsons Detailing, ShineTek, Xpress Detailz, Gtautomtl, Redline Mobile Detailing
  - **These never loaded** (blocked every time): `ceramic coat car`, `paint protection ceramic`, `graphene coating`, all city searches (Toronto, Calgary, Vancouver, Edmonton, Ottawa, Winnipeg, Montreal, Halifax, Saskatoon, Mississauga), `ceramic coating package`, `ceramic coating warranty`, `traitement céramique`, and the advertiser lists for Boucherville, Diamond Touch, Icon Rocklear, Prestige, Guelph Detailing and 604 Mobile. Their single ads that came up in keyword results *are* included.
  - So this is a **sample** weighted toward Ontario. It is not a census of the Canadian market. Prairies and Atlantic Canada are thin.
- **Text only, no visuals.** Images and videos are served from a domain this environment can't reach. The format (video, image, carousel) comes from the ad data. **Visual style** (before/after, owner on camera, water-beading clips) **could not be seen.** Style counts below are based on the **copy** only. Visual patterns are flagged as unverified.
- **Filtering.** Product and bottle sellers, cookware, phone accessories etc. are kept in `ads.csv` as `product/irrelevant` but excluded from the analysis. Installer-recruitment and franchise ads (System X, The Shinery PEI, Tint Express franchise) are tagged `b2b-recruiting`. Non-Canadian shops are tagged `non-canadian-or-offtopic`.
- **Days running** = 2026-12-02 minus "Started running on".

---

## 2. Overview

| | Count |
|---|---|
| Ads captured (all) | 162 |
| Ceramic coating **service** ads (Canadian-delivered) | **62** |
| …unique creatives (same advertiser + same copy merged) | **32** |
| …advertisers | **22** |
| Same shops, non-ceramic offers (tint, PPF-only, dashcam, wraps, gift cards) | 51 |
| Shop ads with no text (video/image only) | 8 |
| Product / irrelevant | 28 |
| B2B recruiting | 8 |
| Non-Canadian / off-topic | 5 |

**Longevity of the 62 ceramic service ads**

| Still running after | Ads | Unique creatives | Advertisers |
|---|---|---|---|
| 30+ days | 56 | 29 | 21 |
| 60+ days | 54 | 28 | 20 |
| 90+ days | 49 | 24 | 18 |
| 180+ days | 32 | 16 | 14 |
| 365+ days | 11 | 7 | 5 |

So most ceramic service ads are evergreen: shops find one that works and leave it running for months. Only seasonal promos (Black Friday, holiday) are newer than 30 days.

**Format** (62 ads): video 41 · image 18 · carousel 2 · multi-image 1. By unique creative: video 20, image 9.
**Placements:** almost all run Facebook + Instagram. 9 ads (The LAB group) are Instagram-only.

---

## 3. Top winners (longest-running / most duplicated)

Copy is verbatim (trimmed with "…" where long). Full text is in `ads.csv`.

| # | Advertiser (region) | Running | Dupes | Format | CTA → destination | Offer |
|---|---|---|---|---|---|---|
| 1 | **The LAB Mississauga** (GTA, ON) | **1,419 days** (since 2023-01-13) | 1 | Video | Send message → Instagram DM | $299 all-in, 2-yr warranty |
| 2 | **The LAB Mississauga** | 1,120 days ×2 creatives | 1 each | Video | Instagram DM | **$199** all-in, 2-yr warranty |
| 3 | **thelab.niagara** (Niagara, ON) | 991 days | 1 | Video | Instagram DM | **$199** full body |
| 4 | **Marsh Professional Detailing** (NS) | 1,141 days | 1 | Image | Messenger | Packages "from $150" (ceramic listed) |
| 5 | **Papa's Precision Detailing** | 819 days | 1 | Carousel | WhatsApp | none; a showcase of one car |
| 6 | **Brighter Day Detailing** (Hamilton, ON) | 531–532 days | **5 ads** | Video | **Get offer → instant form** | Free interior coating, first 10 |
| 7 | **Vice Car Styling & PPF** (Vaughan/GTA) | 314 days | **8 ads**, `versions` 2 | Video + image | Get offer → instant form | **$1,597** PPF+ceramic ($2,197+ value) + free windows & wheels, next 10 |
| 8 | **Triple Black Inc** (Vancouver, BC) | 313 days | **8 ads**, `versions` 2 | Video + image | Get offer → instant form | **$1,797** same template |
| 9 | **ShineTek** (region not stated) | 302 days | 2 | Image + video | Messenger | "First 10 truck owners get a special discount" |
| 10 | **Boucherville Esthétique Pros** (Montreal) | 230 days | 3, `versions` 2 | Video | Get offer → instant form | $1,597 same template |
| 11 | **Icon Rocklear Ontario / Auto Artists** | 223 days | 1 | Video | Get offer → website booking | From $1,799, **15-yr warranty**, free full detail |
| 12 | **ShineTek** | 145–155 days | **8 ads** | Video + image | Messenger | **FREE interior & exterior detail** with coating, "few spots remain" |

### Verbatim copy of the top winners

**#1–3: The LAB group ($199/$299 price card, Instagram DM).** These are the longest-running ceramic ads in the sample.
> "☑️ Exterior Decontamination ☑️ 9H Hardness ☑️ Ceramic Coating ☑️ 2 Year Warranty ☑️ Guaranteed Mirror Finish ✨ All in for $299 ✨" (The LAB Mississauga, 1,419 days)

> "All in for $199 ☑️ 2 Years Warranty ☑️ 9H Ceramic Coating ☑️ Guaranteed Hydrophobic Effect ☑️ Guranteed Showroom Finish" (The LAB Mississauga, 1,120 days)

> "✅ Ceramic Coating FULL BODY ✅ Water & Dust Resistant ✅ One Stage Polish ✅ Showroom Shine ❗️ JUST $199 ❗️" (thelab.niagara, 991 days)

The LAB uses the same play on other services, for example "All 4 Rims Blacked Out ✨ Just $99 ✨" (1,437 days). Their newest ceramic ad (148 days) uses ceramic as a **low-priced add-on to a bigger ticket**: "🔥 PPF Starting at $999 ✨ Add Ceramic Coating for ONLY $199".

**#6–8, #10: The agency template (4 shops, 24 ads, 4 cities)**
> "[SPECIAL OFFER] $1597 FULL FRONT END PPF & CERAMIC COATING OFFER
> 🚨GTA AND SURROUNDINGS🚨
> Full Front End PPF & Ceramic Coating package for as low as $1597! For a limited time, you can get your Investments protected at a HUGE discount ($2197+ VALUE) for this winter and future seasons😱
> IF THAT'S NOT CRAZY ENOUGH...
> ✅FREE WINDOWS AND WHEELS CERAMIC COATING FOR THE NEXT 10 PEOPLE✅, just let us know when and where, and let's rock and roll!
> Our process includes: 🛡️ Exterior Wash, FLAWLESS MIRROR REFLECTION 🛡️Stage 1 Paint Correction / Polish (IF NEEDED) 🛡️ Claybar Decontamination 🛡️ Paint Enhancement 🛡️Full Front End PPF 🛡️Full Vehicle Ceramic Coating (FREE COATING ON ALL WINDOWS & WHEELS INCLUDED)
> In less than 1 day, you could transform your car 😱 There's no better time to do this than now!
> 👉Click "Get Offer" to claim the special offer…" (Vice Car Styling & PPF, 314 days)

The same text runs word-for-word at Triple Black (Vancouver, $1,797) and Boucherville (Montreal, $1,597), with only the city and season swapped. Brighter Day (Hamilton, 532 days) runs an older version with no price: "FREE INTERIOR CERAMIC COATING FOR THE FIRST 10 PEOPLE". Identical copy across unrelated shops points to one marketing agency selling this funnel. The fact that its clients keep it running for 230–530 days is the strongest "it works" signal in the data.

**#9: ShineTek truck ad** (audience callout + problem first)
> "ATTENTION TRUCK OWNERS: Your truck isn't just a vehicle, it's your workhorse, your pride, your investment. But every mile it takes a beating from rock chips, road salt, mud, UV rays, and harsh weather. STOP THE DAMAGE BEFORE IT STARTS! … 🛑 EXCLUSIVE OFFER: First 10 truck owners get a special discount! 🛑"

**#11: Icon Rocklear / Auto Artists** (premium, long warranty, website booking)
> "Want your paint to look freshly detailed for the next 15 years? Get guaranteed protection against spider swirls, rock chips, wash marks, UV fade, winter salt and more. … a 15-year automotive warranty with ZERO maintenance fees. … For a limited time, every ICON Rocklear booking at AUTO ARTISTS includes a full detailing … Prices starting from $1,799."

**#12: ShineTek free-detail bonus** (8 copies running at once)
> "If you've been putting off protecting your vehicle, this is your wake-up call. … For a limited time, receive a FREE Interior & Exterior Detail with every Nano Ceramic Coating package. Only a few spots remain. Secure your spot before they're gone."

---

## 4. Offer patterns

Counted across the 62 ceramic service ads. "Uniq" = unique creatives; "Adv" = number of advertisers using the pattern.

| Offer element | Ads | Uniq | Adv | Examples (verbatim) |
|---|---|---|---|---|
| **Limited time / seasonal** | 42 | 14 | 12 | "For a limited time…", "BLACK FRIDAY SPECIAL!", "Holiday special!" |
| **Scarcity: first/next N, spots left** | 38 | 9 | 7 | "FOR THE NEXT 10 PEOPLE", "First 10 truck owners", "Only 4 spots left", "limited slots this month!" |
| **Free add-on** (not discount) | 35 | 7 | 6 | free windows & wheels coating · free interior coating · "FREE Interior & Exterior Detail" · "$500 in window, interior, and wheel protection FREE" · free full detail (Icon) |
| **Price shown in ad** | 34 | 17 | 13 | $179 · $199 · $299 · $399 · $500/$1,000 · $599 · $1,597 · $1,797 · $1,799 |
| **Paint correction / prep included** | 31 | 11 | 11 | "Stage 1 Paint Correction / Polish (IF NEEDED)", "every coating package starts with proper preparation" |
| **PPF + ceramic bundle** | 30 | 10 | 10 | "Full Front End PPF & Ceramic Coating package", "Front Bumper PPF + Ceramic Coating Package… just $599" |
| **Value anchor** (strike price) | 25 | 5 | 5 | "($2197+ VALUE)", "almost half price", "HUGE discount" |
| **"Starting at / as low as"** | 23 | 7 | 7 | "as low as $1597", "Starting at just $399", "Prices starting from $1,799" |
| **Warranty / guarantee** | 12 | 11 | 7 | 2-yr (LAB) · 5/10-yr (604 Mobile) · 12-yr PPF (Tico) · 15-yr (Icon) · "Lifetime Warranty" (Diamond Touch) |
| **Free quote / consultation** | 7 | 6 | 5 | "Get Your FREE Quote", "FREE ON CALL CONSULTATION" |
| **% off** | 2 | 2 | 2 | "SAVE 10% on the ceramic coating" (bundle) · "$50/$100 OFF" tiers |
| **Financing / monthly payments** | **0** | 0 | 0 | none found |

**Price points seen (ceramic or ceramic bundle):**
- **Entry tier, $150–$399:** The LAB $199/$299 · Tint Express $179 (Black Friday) · Diamond Touch "starting at $399" (with lifetime warranty) · Marsh "packages from $150"
- **Mid tier:** 604 Mobile "5 Year ceramic coating for $500 / 10 year for $1000" (with "CONDITIONS MAY APPLY") · Tico "$599" front-bumper PPF + ceramic
- **Bundle tier, $1,597–$1,799:** the agency template's PPF + ceramic · Icon Rocklear from $1,799

### What the offers say works (interpretation)
1. **Free add-on beats % off.** Free windows/wheels/interior coating, or a free detail, appears in the most-duplicated ads (the agency template, ShineTek). A plain % discount shows up in only 2 ads. A free extra protects the headline price and makes the deal feel like more.
2. **Make ceramic part of a bigger ticket.** 10 of 22 advertisers sell ceramic with PPF. The long-running agency funnel is a $1.6–1.8k PPF + ceramic package, not ceramic alone. The LAB uses ceramic as a $199 add-on to $999 PPF.
3. **A low published price with DM booking runs longest.** The three longest-running ceramic ads (991–1,419 days) are all a $199–$299 all-in price card asking people to DM on Instagram. (We can't see how much they upsell after the DM.)
4. **Scarcity is nearly universal:** "first/next 10" is used verbatim by 3 different advertisers.
5. **Warranty length is a weapon at the premium end** (15-year, lifetime, 10-year) but appears in only 7 of 22 advertisers' ads.

---

## 5. Style patterns

**These counts come from the ad copy.** Visual patterns couldn't be checked because the media was blocked (see §1).

| Style element (copy) | Ads | Uniq | Adv | Example |
|---|---|---|---|---|
| Emoji checklist of benefits (✅ ☑️ ✔ 🛡️) | 38 | 17 | 12 | "☑️ 9H Ceramic Coating ☑️ Showroom Finish + Hydrophobic…" |
| Urgency emoji / caps (😱 ‼️ 🔥) | 36 | 14 | 12 | "IF THAT'S NOT CRAZY ENOUGH…" |
| **City callout in first line** | 33 | 12 | 10 | "🚨HAMILTON AND SURROUNDINGS🚨", "London Car Owners! 👋" |
| **Problem first** (salt, chips, swirls, fading, bird droppings) | 24 | 15 | 10 | "rock chips, road salt, mud, UV rays, and harsh weather"; "Stop wasting money on waxes that disappear after a few washes" |
| Step-by-step "Our process includes" | 25 | 5 | 5 | agency template; "Every Ceramic Package Includes" (Redline) |
| Hydrophobic / water-beading benefit | 12 | 10 | 7 | "Hydrophobic Barrier – Water, mud, and dirt slide right off" |
| Certified / brand authority | 11 | 9 | 7 | "IGL Coatings Master Applicator" (Prestige, Victoria); "Ceramic Pro"; "ICON Rocklear" |
| Reviews / social proof | 7 | 6 | 5 | "83 five-star reviews"; "150+ five-star reviews"; "Victoria's highest-rated" |
| Audience callout | 4 | 3 | 2 | "ATTENTION TRUCK OWNERS"; "Just bought a new car? Read this before you drive it." |
| Before/after or car showcase (in copy) | 3 | 3 | 3 | "2005 Porsche 911 receives 2 step paint correction…" (819 days); "Check out this 70s Chevelle! Paint corrected and Ceramic coated" |
| Education / objection handling | 2 | 2 | 2 | "What's stopping you? If the answer is 'I don't know enough about it,' you're not alone." (Redline) |

**Format signal:** video is 2:1 over image among ceramic service ads (41 vs 18). Of the 8 advertisers with a ceramic ad running 300+ days, 6 use video (the exceptions are Marsh, an image, and Papa's, a carousel). The LAB's long runners are short videos with the price card as the caption, so the video most likely does the showing (gloss, beading) and the caption does the selling. **[Unverified: inferred from format + copy, not viewed.]**

**Not verifiable here:** owner-on-camera/UGC, water-beading clips, before/after split screens, price-card graphics. To check these, open the top ads in the Ad Library in a normal browser. The `ad_archive_id` links are `https://www.facebook.com/ads/library/?id=<ad_archive_id>`.

---

## 6. Hook formulas (first lines, verbatim)

1. **City siren:** "🚨[CITY] AND SURROUNDINGS🚨" (agency template, 4 cities) / "London Car Owners! 👋"
2. **Price-first:** "$199 ☑️ 9H Ceramic Coating…", "🔥 CERAMIC COATING STARTING AT JUST $399! 🔥", "Premium Ceramic Coating – $179"
3. **Audience call-out:** "ATTENTION TRUCK OWNERS:", "Just bought a new car? Read this before you drive it."
4. **Procrastinator nudge:** "If you've been putting off protecting your vehicle, this is your wake-up call." (ShineTek, 8+ ads)
5. **Long-term promise:** "Want your paint to look freshly detailed for the next 15 years?" / headline "15 Years of Shine. One Visit."
6. **Objection question:** "🤔 Have you thought about getting your vehicle ceramic coated? What's stopping you?"
7. **Enemy = wax:** "Stop wasting money on waxes that disappear after a few washes."
8. **Car showcase:** "2005 Porsche 911 receives…", "Check out this 70s Chevelle!"

---

## 7. CTA and landing type

| Destination | Ads | Unique creatives | Who |
|---|---|---|---|
| **Meta instant form** ("Get offer" / "Get quote" → fb.me) | 29 | 8 | Agency template shops, Tico Clean, Tint Express |
| **Messenger DM** ("Send message") | 17 | 8 | ShineTek, Dawsons, Gtautomtl, Marsh, Redline, Gary's |
| **Instagram DM** | 7 | 7 | The LAB group, 604 Mobile |
| Website (quote/booking/packages) | 4 | 4 | Icon Rocklear, Guelph, Prestige, Wolfe |
| WhatsApp | 1 | 1 | Papa's |

- **Lead forms dominate the high-ticket bundles.** Every $1,597–$1,797 agency-template PPF + ceramic ad goes to an instant form ("Get offer"). The one other premium offer (Icon Rocklear, from $1,799) uses "Get offer" to a website booking page.
- **The long-running low-price offers go to DM.** The LAB's $199–$299 ads (991–1,419 days) send people to Instagram chat, which is a quick, casual booking. (Exceptions: Tint Express's $179 Black Friday ad uses an instant form, and Diamond Touch's $399 ad uses "Sign up".)
- **Website landing is rare** (4 of 22 advertisers) and limited to premium or certified-brand shops (IGL, Rocklear).

---

## 8. Gaps: what nobody is doing

These were checked against all 62 ceramic service ads (plus the 51 non-ceramic ads from the same shops):

1. **Financing / monthly price.** 0 ads. No "$X/month", Affirm, or "split it into 3 payments", even on $1,600–$1,800 bundles.
2. **Winter-specific positioning.** Salt shows up only as a bullet point. No ad leads with a Canadian-winter story (salt brine, slush, "wash in 2 minutes at -15°C") or a pre-winter deadline.
3. **Proof of durability.** No "2 years later" follow-up on a customer car, no beading test on an old coating, no mileage numbers.
4. **Real customer voices.** Reviews appear only as counts ("83 five-star reviews"). No quoted testimonial, customer name or customer on camera in the copy.
5. **Price transparency by vehicle size.** Nobody shows a simple car/SUV/truck price table. Only "starting at" or "as low as".
6. **Maintenance plans / memberships.** No coating-maintenance subscription or annual top-up plan advertised.
7. **New-car delivery angle.** Only 1 ad (Guelph) speaks to new-car buyers, and none counters the dealer's own protection package with a price comparison.
8. **French-language ads.** Even the Montreal shops (Boucherville, Gtautomtl) run in English. (The French keyword search was blocked, so this is a weak signal.)
9. **Risk reversal.** "100% Satisfaction Guaranteed" appears once (Tico). No specific promise (e.g., re-do if water stops beading).
10. **Cost-of-inaction maths.** Only Redline ("A ceramic coating is cheaper than repainting it later") touches it. No one puts a number on repaint or resale loss.

---

## 9. Original ad angles and offers to test

Inspired by what's working, not copied. Each one names the pattern it borrows and the gap it fills. Swap in your real prices, warranty and city.

1. **"Salt Season Shield" (winter-deadline offer)**
   *Hook:* "Road salt starts eating your clear coat the week the brine trucks come out. We have [N] coating slots left before then."
   *Offer:* ceramic package + free undercarriage salt rinse voucher(s) for the winter.
   *Borrows:* free add-on + scarcity + problem first. *Fills:* the winter-story gap.

2. **"Pay for it like a phone"**
   *Hook:* "Full ceramic protection for about $[X]/month. Less than one car wash a week."
   *Offer:* financing or a 3–4 payment split on your mid/top package. Show the monthly number big on the creative.
   *Fills:* financing (0 competitors). Pair with an instant form, as the bundles do.

3. **"The 2-Year Water Test" (proof video)**
   *Creative:* revisit a car you coated 1–2 years ago. Hose it on camera, show the beading, have the owner say one line.
   *Offer:* "Book this month → free 12-month check-up and top-up."
   *Fills:* proof of durability + real customer voice.

4. **"Car / SUV / Truck: one price, no surprises" (price card)**
   *Creative:* a clean 3-row price table (vehicle size × package) with your warranty years. CTA "Send message".
   *Borrows:* the LAB's long-running price card + DM. *Fills:* transparency gap. Low friction for price shoppers.

5. **"Skip the dealer package"** (new-car buyers)
   *Hook:* "Your dealer quoted $[X] for 'paint protection'? Ask them what brand and how many years. Here's ours."
   *Offer:* new-car-delivery package (decon + light polish + coating), booked within 30 days of purchase.
   *Borrows:* audience callout. *Fills:* new-car angle and comparison.

6. **"Bundle the front end": your own version of the PPF + ceramic play**
   *Offer:* front-bumper or full-front PPF + full-body ceramic at one package price, with **a free extra instead of a discount** (glass coating or wheel faces, or an interior protection add-on).
   *Note:* this is the most proven offer *structure* in the data (4 shops, 230–530 days). Write your own copy rather than reuse the template wording, which is clearly agency boilerplate and already running in multiple cities.

7. **"Beading guarantee" (risk reversal)**
   *Hook:* "If water stops beading on your paint within [N] months, we redo the coating free."
   *Fills:* risk reversal (nobody makes a specific promise). Works with any price tier.

8. **"Truck & work-vehicle" audience ad**
   *Hook:* "Your truck pays the bills. Mud, salt and job-site dust slide off a coated truck."
   *Offer:* truck-size package + free bed/wheel coating for the first [N] bookings.
   *Borrows:* ShineTek's 300-day truck callout. Can be extended to contractors/fleet (2–3 vehicles → package price).

**Testing suggestions:**
- Run 2–3 of these as separate ad sets.
- Use video for the proof angles (#3, #8) and a static price card for #4.
- Use an instant form for high-ticket bundles (#2, #6) and Messenger/IG DM for low-friction offers (#4).
- Track cost per lead **and** booked revenue per lead. DM leads are usually cheaper but colder.

---

## 10. Files

- `ads.csv`: all 162 ads. Key columns: `category`, `ceramic_focus`, `advertiser`, `region`, `start_date`, `days_running`, `versions` (Meta's "N ads use this creative"), `same_copy_ads_from_advertiser`, `platforms`, `format`, `hook`, `headline`, `primary_text`, `cta_button`, `landing_type`, `landing_domain`, `prices_mentioned`, `years_mentioned`, `offer_tags`, `style_tags`, `found_via`.
- Offer and style tags were applied by keyword rules over the ad text, then spot-checked by hand. Treat counts as approximate.

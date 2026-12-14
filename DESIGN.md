# SERIOUS DESIGN CHALLENGE — Can Surplus Food Travel on Trips That Already Exist?

STATUS: DESIGN / VISION ONLY. Novelty: UNKNOWN. Patentability: UNKNOWN.
Not assumed novel. Not assumed safe. Not assumed worth building.
Research date: 2026-12-14. Sources cited inline; full list in docs/01-prior-art.md.

## 1. PRIOR ART FIRST

| System | What exists | Similar | Genuinely different from proposal | Safety / liability model | Who moves food | Free/paid | Recipient |
|---|---|---|---|---|---|---|---|
| Food Rescue Hero | Nonprofit platform (from 412 Food Rescue, Pittsburgh, 2016); volunteers claim rescues near them, deliver donor→nonprofit; reported tens of millions of pounds, multi-city | Volunteer surplus transport, app matching, nonprofit destinations | Volunteers typically make a dedicated rescue trip (<1h); not route-compatibility-first against a pre-existing personal trip | Vetted donors; background checks reported; recipients pay nothing | Volunteer drivers | Free/volunteer | Nonprofits, sometimes households |
| Food Rescue US | Since 2011; web/app; donors, volunteer rescuers, receiving agencies; dozens of locations, 25+ states; ServSafe required of site directors | Direct donor→agency transfer, scheduling, impact records | Rescue is the trip's purpose; recurring/single rescues claimed by schedule/area, not detour-bounded existing trips | Site-director ServSafe; agency receiving model | Volunteers, own cars | Free; donation-funded | Social-service agencies |
| Roadie | UPS company; "on-the-way" crowdsourced delivery since 2015; drivers choose gigs fitting routes; background/DMV checks, ratings, insurance, tracking, proof of delivery | Existing-trip capacity, route-fit gig choice, no-penalty decline | Commercial paid parcels/retail; no food-safety gate, no recipient privacy model, no free mode | Prescreening, ratings, cargo insurance | Paid gig drivers | Paid (sender pays; driver keeps majority) | Customers/homes |
| PiggyBee | Since 2012, Brussels; crowdshipping/crowdshopping; travelers post routes, seekers post items; tip/reward, escrow, ratings | Traveler route posted first; item rides along | General parcels, often long-distance/international; negotiation/tip model; no food safety, no receiving-point model; critical-mass problem openly noted | Profiles, ratings, escrow | Travelers/commuters | Tip/reward + commission historically | Individuals |
| Olio | Neighbor free food sharing; shops surplus collected by "Food Waste Heroes" volunteers | Free surplus, household givers, volunteers | Recipient usually collects; no route matching | Community guidelines (detail UNKNOWN here) | Recipient / volunteers | Free listings, freemium | Neighbors directly |
| Too Good To Go | Surprise Bags of unsold food, discounted, collect in window | Surplus from businesses, anti-waste | Sale + self-pickup; no transport layer | Business food rules | Buyer collects | Discounted purchase | Paying customers |
| Careit | LA-based; business posts donation, nearby nonprofit claims, nonprofit's driver collects; records/weights; Food Movers schedule runs | Donor→nonprofit matching, records, LA presence | Transport is nonprofit-arranged run, not existing-trip matching | Donation records; allergen labeling guidance; TCS cooling guidance in onboarding | Nonprofit staff/volunteers, Food Movers | Free marketplace (business model detail partly UNKNOWN) | Nonprofits; Freshcue students |
| FoodCloud | Ireland; tech connects retailers/supply chain surplus to charities; warehouses for large quantities | Retail surplus→charity at scale | Charity collects / warehouse logistics; not existing personal trips | Charity food-handling model | Charities / logistics | Funded model (detail UNKNOWN) | Charities |
| Karma | Sweden; restaurants sell specific surplus items at discount, commission | Surplus sale, item choice | Sale + pickup; Sweden-centric | Business rules | Buyer collects | Discounted purchase | Customers |
| Flashfood | Grocery near-date markdowns up to ~50% off, pay in app, collect in store zone | Grocery surplus | Sale + pickup | Store rules | Buyer collects | Discounted purchase | Customers |
| Community fridges | Public fridge, anyone donate/take; LA network since 2020; legal gray areas, code citations reported | Free access, no questions, neighborhood point | No transport; fridge is destination; hygiene/code risk | Emerson Act likely covers many; local codes vary | Donor brings, recipient takes | Free | Anyone, directly |
| Volunteer food-rescue networks generally | Churches, pantries, gleaners, Second Harvest-type networks | Trusted receiving points, food handling norms | Dedicated trips/routes | Good Samaritan laws, agency rules | Volunteers/staff | Free/volunteer | Agencies/people |
| Crowdshipping generally | Roadie, PiggyBee, others | Existing capacity | Parcels, paid, trust/insurance problems | Ratings/escrow/insurance | Travelers/gig drivers | Paid/tip | Individuals |

What has already failed or struggles (evidence-bounded): PiggyBee itself names critical mass as main issue; community fridges in LA faced health/property code enforcement; crowdshipping marketplaces generally face two-sided liquidity (Roadie's own account). UNKNOWN: failure rates of specific food-rescue apps; do not invent.

Conclusion: **No component is new.** Volunteer rescue exists. On-the-way delivery exists. Free sharing exists. Discounted surplus exists. Community receiving points exist. The only candidate difference is the *integration discipline*: (a) match only against a declared pre-existing trip with measured detour, (b) hard food-safety gate before matching, (c) approved receiving points only, (d) recipient story never shown to driver, (e) free mode with anti-exploitation boundary. Novelty remains UNKNOWN; this may be "existing components, better workflow" — which can still be useful, and can still fail.

## 2. SIMPLEST HUMAN EXPERIENCE
Three sentences only:
- I HAVE EXTRA FOOD (giver: category, sealed?, quantity, ready window, pickup point)
- I CAN USE FOOD (receiving point: categories accepted, hours, storage capability, capacity today)
- I'M ALREADY GOING THAT WAY (traveler: origin area, destination area, departure window, mode, capacity, handling capability)
System answers one question: can these three safely create a transfer with small measured detour? If not: no match, no nagging. Complexity must earn its place later.

## 3. TRANSPORTATION AS EXISTING CAPACITY
Modes considered: walking, bicycle, motorcycle, car, bus, metro/train, commercial vehicle, nonprofit vehicle. MVP: car/bike/walk only (see §9).
**Route Compatibility** (measurable, no invented optimum): for a declared trip A→B and transfer P→D, compute added distance = dist(A,P)+dist(P,D)+dist(D,B) − dist(A,B); added time similarly with traffic/transit schedule; plus pickup deviation, drop-off deviation, deadline feasibility, handling fit. Report added minutes and added km to traveler *before* acceptance. Thresholds are pilot variables, pre-registered as test arms (e.g. ≤5, ≤10, ≤15 added minutes), not asserted optima. A transfer that creates a new trip is out of scope for FREE ON-MY-WAY mode; it belongs to volunteer-rescue or paid modes, labeled as such.

## 4. "ON MY WAY — FREE DELIVERY"
Traveler voluntarily activates per trip (never always-on tracking by default). Sees only compatible transfers. Card shows: pickup area (not exact address until accept), drop-off receiving point, food category, size/weight, extra distance, extra time, handling requirement, pickup window, delivery window. ACCEPT / IGNORE. Ignore = no penalty, no streaks, no guilt copy, no reduced future visibility. One active transfer per trip in MVP.

## 5. RECIPIENT PRIVACY
Driver never sees income, medical condition, religion, immigration status, hardship, or family story. MVP delivers to receiving points, so there is no individual recipient in the driver's view at all. Handoff: receiving point name/address, contact role (not personal phone; in-app relay), code word/QR. Exact giver address revealed only after accept and only for pickup window. Location data: coarse areas before accept; route data minimized, retention-limited (policy in docs/05).

## 6. FOOD SAFETY GATE (overrides route efficiency)
Gate inputs: category; sealed/opened; prepared/home-cooked/commercial; time since preparation; temperature requirement; vehicle/storage capability (insulated bag, ice packs, refrigeration); maximum transport time; allergens labeled; tamper state; pickup readiness; receiving storage.
Rules (design, to be validated with LA County Environmental Health): TCS food cold ≤41°F, hot ≥135°F (FDA Food Code danger zone 41–135°F); consumer 2-hour rule (1 hour above 90°F) as conservative bound; California guidance found: cold transport not exceed 45°F, hot not below 135°F, transport ≤30 min unless refrigerated — treat stricter bound as pilot default pending local confirmation. If any requirement unmet or unknown: **NO MATCH**. Unknown is not safe. Temperature evidence: giver attests starting temp/time; receiving point may reject on arrival without penalty to anyone; rejection is data, not blame.

## 7. DIFFERENT FOOD, DIFFERENT RULES
MVP allowed: factory-sealed packaged food (in date or lawful past best-by with good-faith wholesome evaluation), whole fresh produce, bakery products (commercial, same-day), selected commercial prepared food only if sealed, labeled with allergens + prep time, and transport within gate.
MVP excluded: home-cooked food, opened packages, leftovers, hot food, frozen products (thaw risk without verified cold chain), chilled groceries requiring refrigeration unless insulated+ice+short window proven in pilot arm. Exclusion is safety/liability discipline, not judgment of givers.

## 8. DESTINATIONS
MVP: approved receiving points only — nonprofit, food pantry, community fridge *with named responsible operator and code compliance confirmed*, community center. Recipient pickup from receiving point. Direct home delivery: LATER only, if ever, after privacy/safety evidence. Rationale: receiving points solve recipient privacy, storage, rejection authority, and Emerson Act nonprofit-distribution structure simultaneously.

## 9. BUS AND TRAIN QUESTION
Evaluated, **removed from MVP**: storage/temperature control weak, transfers/delays break windows, transit rules on food/odor/size vary (UNKNOWN per agency), handoff reliability low, burden on traveler high. Revisit only for sealed shelf-stable small items on a single-seat ride with station-adjacent receiving point, as a separate pilot arm. Complexity currently outweighs value.

## 10. MULTI-HOP QUESTION
**REJECT for MVP; LATER only with evidence.** Each hop adds handling, delay, temperature risk, loss, coordination failure, and accountability gaps. Single-hop donor→traveler→receiving point only.

## 11. FREE DELIVERY MUST REMAIN FREE
Recipient pays $0. No mandatory tip, no moral debt, no later obligation, no public gratitude score, no social-pressure mechanics, no leaderboard of recipients. Traveler may receive private thanks via system if receiving point chooses; never required, never scored publicly.

## 12. BUSINESSES CANNOT EXPLOIT FREE LABOR
Boundary: SURPLUS RESCUE = food that would otherwise be wasted, donated free, irregular or end-of-day, to receiving point. COMMERCIAL DELIVERY = sold food, customer orders, predictable logistics the business would otherwise pay for. Abuse detection: volume/frequency patterns resembling scheduled logistics, sold-item flags, same-route daily dependence, recipient = customer address (blocked by design), business requesting specific driver, marketing use. Consequences: warning → paid-mode requirement → removal. Businesses may fund the commons; they may not buy conclusions or priority.

## 13. FOOD ACCESS PAYMENT MODES
Food price and transport price are separate axes, never mixed in UI or accounting.
Food: FREE / PAY WHAT YOU CAN / DISCOUNTED SURPLUS / GIFT FORWARD / OPTIONAL PAY LATER / REGULAR PURCHASE.
Transport: FREE ON-MY-WAY / VOLUNTEER RESCUE / PAID DELIVERY / SELF PICKUP.
MVP uses only FREE food + FREE ON-MY-WAY transport to keep liability/privacy clean. Other modes are later, separately reviewed. Note: Emerson Act protection structure assumes free or Good Samaritan reduced price distribution through nonprofit (or qualified direct donor at zero cost); paid modes change legal analysis — LEGAL REVIEW REQUIRED before any paid mode.

## 14. MATCHING PRIORITIES
Fair mechanism, no poverty score, no wealth/reputation winner: hard filters first (safety gate, receiving capacity, window), then rank by perishability urgency, added detour burden (lower first), receiving-point accessibility/alternatives (points with fewer alternatives get rotation priority), and lottery among near-equal matches to prevent gaming. Traveler choice remains final; system proposes, human disposes.

## 15. "ASK NO QUESTIONS" PRINCIPLE
Survives red-team as formal rule: **The driver transports food, not the recipient's personal story.** Necessary: pickup point, drop-off point, category, weight/size, handling, windows, handoff code, safety flags. Unnecessary: why food is needed, who eats it, recipient identity. Private: all §5 fields. UI contains no free-text story field shown to drivers; giver/receiver notes are operational only and moderated.

## 16. SAFETY AND TRUST
Protections without universal social-credit score: verified identity for travelers/givers/receiving points (proportionate, MVP: phone + ID check via provider — privacy tradeoff stated), receiving-point-only delivery (kills stalking/address exposure), in-app relay comms, handoff codes, photo of sealed load at pickup (food, not people), allergen label requirement, no-show handling by re-match not punishment spirals, bot resistance via rate limits + verified receiving points, fraudulent nonprofit checks (EIN/registry verification where applicable), incident review by humans, narrow role-specific reliability records (completed/failed transfers) visible only as needed, expiring, appealable. Theft/tampering bounded by sealed-only MVP + receiving rejection right; not solved absolutely.

## 17. LIABILITY AND INSURANCE (US / California / Los Angeles)
Labels: FACT = sourced; LEGAL REVIEW REQUIRED; UNKNOWN. This is not legal advice.
- FACT: Federal Bill Emerson Good Samaritan Food Donation Act, 42 U.S.C. §1791, protects donors/gleaners donating apparently wholesome food in good faith to nonprofit for distribution to needy individuals at zero cost or Good Samaritan reduced price; protects nonprofits distributing; 2023 amendment added qualified direct donors donating directly at zero cost; exception: gross negligence / intentional misconduct; does not supersede state/local health regulations.
- FACT: California Good Samaritan Food Donation Act (AB 1219, 2017) expanded Civil Code §1714.25 protection to persons/gleaners, narrowed exception to gross negligence/intentional misconduct, allows food facilities to donate directly to end recipients (Health & Safety Code §§114432–114435).
- FACT: LA County food donation guidelines cite contamination protection, sanitary food-grade containers, clean vermin-free transport vehicles.
- FACT (guidance found): California county guidance: cold transport ≤45°F, hot ≥135°F, ≤30 min unless refrigerated.
- LEGAL REVIEW REQUIRED: whether volunteer traveler is covered as donor/distributor/agent of nonprofit; platform operator liability; vehicle insurance (personal auto policy exclusions for delivery-like activity even unpaid); workers/volunteer injury; community-fridge operator status; food-handler training requirements; SB 1383 edible-food recovery obligations interaction.
- UNKNOWN: insurer treatment of free on-my-way carriage; local enforcement posture per receiving-point type.
Design consequence: MVP structure (donation → nonprofit receiving point → free distribution) is chosen partly to fit the clearest statutory pattern; insurance must be bound before pilot, not after.

## 18. DIRECT COMPARISON
- vs Food Rescue Hero: Hero proves volunteers move surplus at scale with dedicated rescues. Proposal differs only in detour-bounded existing-trip matching + privacy/safety formalization. If Hero-style rescue already serves a neighborhood well, proposal adds little there — pilot must compare against it, not against nothing.
- vs Food Rescue US: same; their ServSafe site-director model is stronger operationally than a pure app. Proposal must not be weaker on food safety.
- vs Roadie: Roadie proves on-the-way matching, screening, insurance, tracking. Proposal removes payment (removing Roadie's incentive engine — a real risk), adds food-safety gate and receiving points.
- vs PiggyBee: PiggyBee proves route-first posting; also warns critical mass is the hard problem. Proposal narrows geography/food/destination to make density achievable.
Meaningful value beyond existing systems: UNPROVEN. Hypothesis: detour-bounded free carriage unlocks trips that dedicated-rescue volunteers won't make and paid delivery shouldn't serve. Pilot decides.

## 19. WEBSITE + iOS + ANDROID
One shared platform, common backend, common safety policy; web first for pilot (fastest iteration, no app-store delay), iOS/Android wrappers/native later only if pilot passes. Roles: giver, receiver (receiving point), business, nonprofit, volunteer traveler, administrator/safety reviewer. Spec in docs/12-platform-spec.md.

## 20. MVP
Challenged and tightened: one LA neighborhood cluster; verified businesses + verified receiving points only (household givers LATER — identity/safety load); verified travelers; single-hop; pickup→approved receiving point; sealed + produce + bakery only (commercial prepared food only in second arm); no home-cooked; no home delivery; FREE mode only; manual incident review; human coordinator on call during windows; insulated bags provided. Smaller than default hypothesis where safety demanded.

## 21. REALITY TEST
Pre-registered in docs/11: successful transfers, added distance/time (measured, not self-reported only), food delivered vs wasted, failed pickup/drop-off, safety incidents, privacy incidents, volunteer burden, recipient usefulness, cost per successful transfer. Not downloads/screen time/engagement. PASS/FAIL thresholds fixed before pilot; comparison arm: existing rescue model in same area. All may FAIL.

## 22. RED TEAM
| Attack | Verdict |
|---|---|
| Nobody volunteers (no payment engine) | UNSOLVED until pilot; bounded by narrow geography + existing-trip low burden |
| "Existing route" produces big detours | BOUNDED: measured detour shown pre-accept, caps as test arms, post-trip audit |
| Food spoils in transport | BOUNDED: category exclusions, gate, time/temp bounds, rejection right; never zero |
| Volunteers unreliable | BOUNDED: re-match, receiving-point buffer, no critical dependence |
| Recipients don't want strangers at homes | SOLVED in MVP by receiving-point-only design |
| Businesses exploit volunteers | BOUNDED: boundary + pattern detection + removal |
| Existing rescue orgs already better | UNKNOWN — explicit comparison arm; abandon if beaten |
| Routing cost > food saved | BOUNDED: cost per successful transfer is primary metric; kill criterion |
| Fake drivers/theft/tampering | BOUNDED: verification, sealed-only, codes, photos of load |
| Allergen mislabel | BOUNDED: label requirement, receiving rejection, incident review; UNSOLVED absolutely |
| Privacy leakage via location patterns | BOUNDED: coarse areas, minimization, retention limits |
| Poverty-score creep | SOLVED by rule: no such field exists |
| Insurance gap for volunteer driving | UNSOLVED until bound — pilot blocker |
| Community-fridge code enforcement | BOUNDED: only operator-confirmed compliant points |
| Bot/fake listings | BOUNDED: verified orgs only in MVP |

## 23. GITHUB PACKAGE
This package (~/workspace/surplus-food-on-my-way/) is GitHub-ready. NOT published: repository creation is Touraj's step; no publication claimed.

## FINAL QUESTION
Restaurant has surplus; receiving point can use it; person already driving near both. Minimum safe mechanism: verified giver posts sealed/labeled food with ready window → safety gate passes → system computes detour against traveler's declared trip and shows added minutes/km → traveler accepts freely → pickup with handoff code + load photo → direct single-hop to approved receiving point within time/temp bound → receiving point accepts or rejects → record closes, cost/detour/incidents logged. Everything else earns its place later.

Do not create a trip when a suitable trip already exists.
The driver transports food, not the recipient's personal story.
Food safety overrides convenience.
Reality is the final judge.

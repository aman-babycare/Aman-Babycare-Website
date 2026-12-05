# Photos

Each photo slot maps to a descriptively named file here (the name carries into the built image URL, which helps image search). The slot → file map, alt text (both languages) and crop focus live in `src/lib/photos.ts`. A slot with no file shows a branded panel instead. `.jpg`, `.jpeg`, `.png` or `.webp` all work.

| # | Slot | File | Where it shows |
| --- | --- | --- | --- |
| 1 | `hero` | `caregiver-reading-with-girl-riyadh-home.jpg` | Home page hero |
| 2 | `babysitting` | `babysitter-riyadh-home-toddler.jpg` | Babysitting card + page |
| 3 | (retired) | `hourly-home-cleaning-riyadh-kitchen.jpg` | Replaced by 28 in Nov 2026 (deep-clean rewrite) |
| 4 | `elderly-companionship` | `elderly-companionship-riyadh-majlis.jpg` | Elderly companionship card + page |
| 5 | `pet-sitting` | `cat-sitting-riyadh-home.jpg` | Dog & cat sitting card + page |
| 6 | `pick-up-drop-off` | `school-pick-up-riyadh.jpg` | Pick-up & drop-off card + page |
| 7 | `errands` | `errands-groceries-riyadh-villa.jpg` | Errands card + page |
| 8 | `trust` | `caregiver-welcomed-riyadh-family-home.jpg` | Home page "background-checked" section |
| 9 | `services-hero` | `home-services-riyadh-living-room.jpg` | Top of the Services page |
| 10 | `packages-hero` | `mother-coffee-caregiver-plays-son.jpg` | Top of the Packages page |
| 11 | `how-it-works` | `booking-on-whatsapp-arabic-coffee.jpg` | Home page "How it works" |
| 12 | `first-families` | `mother-daughter-laughing-sofa.jpg` | "Be among our first families" card on the home page |
| 13 | `offer-white-friday` | `white-friday-offer-gifts.jpg` | Offers |
| 14 | `offer-ramadan` | `ramadan-offer-iftar-table.jpg` | Offers |
| 15 | `offer-founding-day` | `founding-day-offer-najdi-courtyard.jpg` | Offers |
| 16 | `offer-eid-al-fitr` | `eid-al-fitr-offer-majlis.jpg` | Offers |
| 17 | `offer-eid-al-adha` | `eid-al-adha-offer-travel-pet-care.jpg` | Offers |
| 18 | `offer-back-to-school` | `back-to-school-offer-bag.jpg` | Offers |
| 19 | `offer-national-day` | `national-day-offer-living-room.jpg` | Offers |
| 20 | `newborn-care` | `newborn-mother-care-riyadh-home.jpg` | Newborn care card + page; the 40-day package page |
| 21 | `night-nanny` | `night-nanny-riyadh-nursery.jpg` | Night Nanny card + page |
| 22 | `live-in-nanny` | `live-in-nanny-school-morning-riyadh.jpg` | Live-in Nanny card + page |
| 23 | `personal-care` | `personal-care-cardigan-elderly-woman-riyadh-home.jpg` | Personal Care card + page |
| 24 | `medication-support` | `medication-support-pill-chart-riyadh-home.jpg` | Medication Support card + page |
| 25 | `health-monitoring` | `health-monitoring-blood-pressure-check-riyadh-home.jpg` | Health Monitoring card + page |
| 26 | `meal-preparation` | `meal-preparation-kabsa-riyadh-kitchen.jpg` | Meal Preparation card + page |
| 27 | `household-support` | `household-support-ironing-laundry-riyadh-villa.jpg` | Daily Household Support card + page |
| 28 | `home-cleaning` | `home-cleaning-deep-clean-fridge-riyadh-kitchen.jpg` | Home cleaning card + page |

The client delivers numbered files in `brand_assets/Website photos/` (`1.png` … `28.jpg`, numbers as above; 23–28 replaced in Nov 2026 by full-size 2528 × 1696 downloads, as the first copies were small previews); they are converted and saved here under the file name above. In Dec 2026 the client replaced 1, 2, 4, 5, 7, 10, 20–28 with new versions showing the caregiver in the green Aman uniform (WhatsApp copies, saved as `<n>.jpeg`); 10 is used by both `packages-hero` and `mother-care`. A photo uploaded from the admin panel (`services/`) still takes the place of the slot photo: Medication Support has one.

Rules: see `docs/build/imagery.md` (modest, Gulf home settings, bright and warm).

## Credits
| Files | Source | Author | Licence |
| --- | --- | --- | --- |
| All files above | AI-generated (Google Gemini, "Nano Banana"), supplied by the client, Oct–Dec 2026 | Client | Client-owned; illustrative, not real staff or clients |

# Handoff — Royal Specialized Dental Clinic
Niche: dentist
Primary language: English
Old site: https://www.royalsdc.ae/ (live, but generic uncustomized theme — see notes below)
New demo (local): demos-royalsdc/index.html
GitHub repo: https://github.com/Aymean/royalsdc-demo
Intended live URL: https://royalsdc.zaylogear.com/
Real WhatsApp: +971503064500 (confirmed via their own site's live wa.me "Book an Appointment" button)
Real phone (landline): +971 2 632 3993
Real email: info@royalsdc.ae
Socials:
- Instagram: https://www.instagram.com/royal_spz_dental_clinic/
- Facebook: https://www.facebook.com/Royalspzdental/
- LinkedIn: https://www.linkedin.com/company/royal-specialized-dental-clinic/

Key real facts used:
- 4.9★ Google rating, 400+ reviews (cross-checked across their own aggregator listings; live counts seen ranged 429–514, used a safe rounded floor)
- 5 real general dentists (all BDS): Dr. Rinsha Abdulrazak (10 yrs), Dr. Pooja Narayanan Kutty (10 yrs), Dr. Neha Nair Ajayakumar (6 yrs), Dr. Greeshma Jose (6 yrs), Dr. Aminath Nashri Kundodi (6 yrs) — 38+ years combined, real headshots scraped from their own site (doctor.php) and matched name-to-photo via the source HTML
- 15 real services listed verbatim from their site (root canal, zirconia crowns, Emax/3D-6D veneers, Hollywood Smile, etc.)
- 3 real verbatim patient testimonials with real names (Abegail Belgica, Angelita Ison, Eduard Ignacio), pulled from their homepage's testimonial slider
- Address: M-01, Emirates House Curtain Building, Behind Green House, Electra Street, Al Danah, Abu Dhabi
- DOH Abu Dhabi license number MF1767 (sourced from third-party clinic directory aggregators, consistent across multiple listings — not independently verified against the DOH registry itself)
- Hours as literally published on their own site: "10:00 AM – 8:00 PM" (their site's day-range label "(Sat–Sun)" was internally inconsistent/likely a template bug, so the demo shows the time only, labeled "as published by the clinic" rather than asserting specific days not reliably confirmed)

New sections added vs old site:
- Real Google rating/review trust badges above the fold (old site displays no rating anywhere)
- A dedicated, photo-backed "Doctors" grid with real names, BDS credentials and years of experience (old site's doctor.php lists this as plain text with tiny 345×298 thumbnails, no bios)
- A polished testimonials section (old site's testimonials are only inside a hard-to-notice homepage carousel)
- A functional WhatsApp booking form (old site's booking form is HTML-commented out/disabled — dead code, doesn't render at all on the live site)
- Full bilingual EN/AR toggle (old site is English-only, no Arabic at all)
- JSON-LD Dentist schema, OG/Twitter tags, proper meta description (old site has none of this)
- Mobile bottom Call/WhatsApp/Book bar (old site has no persistent mobile CTA)

Notes for copywriter (real, verifiable pain points found during research — not fabricated):
- Their real site's dark-background logo variant is a leftover, uncustomized template asset that literally reads "Predent" instead of "Royal" (visible at assets/img/logo-light.webp) — a real, screenshot-able proof the site was never fully finished.
- Two feature-box sentences on their real homepage cut off mid-sentence: "offering round-the-clock ." and "to ensure the ." — unedited template placeholder text still live on their site.
- Their booking form exists only as HTML comments (never rendered) — visitors literally cannot book on their current site.
- CSV-flagged issue: "your current website looks outdated."

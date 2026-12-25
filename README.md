# Stars Garage (Ajman, UAE) — Static Website

Static multi-page website for **Stars Garage** (established 1991, New Industrial Area, Ajman, UAE), built with vanilla HTML, Tailwind CSS (CDN), Lucide icons, and client-side JavaScript backed by published Google Sheets CSV feeds.

## Pages

* `index.html` — Landing page, live status, services overview, and quick links
* `estimate.html` — Individual vehicle service & AED estimate calculator
* `business-vehicles.html` — Commercial fleet & business vehicle overview, brands slideshow, CSV-backed core services grid, and WhatsApp inquiry form
* `business-fleet.html` — Commercial van, pickup, and light truck model selector & AED fleet estimator
* `trusted-businesses.html` — Commercial & brand accounts tile grid and live hours/status sync
* `about.html` — Workshop history (since 1991), snapshot metrics, and repair standards
* `contact.html` — Direct phone/WhatsApp channels, Google Maps directions, hours card, and message form

## Data & Integrations

* **Live Hours & Holidays (`HOURS_HOLIDAYS_CSV_URL`):** Reads schedule and holiday closures from Google Sheets CSV, evaluates current status in the `Asia/Dubai` timezone, and falls back to the built-in UAE shift schedule (`Sat–Thu: 8:00 AM–1:00 PM & 3:00 PM–9:00 PM`, `Fri: 8:00 AM–11:00 AM`).
* **Trusted Businesses & Fleet Brands:** Loaded from Google Sheets CSV candidates with local CSV fallbacks (`trusted-businesses-v3.csv`, `trusted-businesses.csv`).
* **Pricing & Fleet Estimators:** `estimate.html` and `business-fleet.html` read CSV-backed service/model data with fallback arrays and format quote summaries for WhatsApp (`+971 55 828 5216`).

## Conventions & Notes

* **Structured Data:** Each page includes `AutoRepair` JSON-LD with `areaServed`, `openingHoursSpecification`, `telephone`, and unified `New Industrial Area, Ajman, UAE` address details.
* **Navigation & Footer:** Shared top utility bar, sticky header, `Pages` footer links (`business-fleet.html`, `trusted-businesses.html`, etc.), `pb-20 sm:pb-12` footer clearance, and floating WhatsApp button at `bottom-20`.
* **Disclaimers:** AED estimates shown in the calculators are indicative and subject to physical inspection and parts availability.

## Local Preview

Serve the folder over HTTP (required for `fetch()` CSV calls):

```bash
python -m http.server 8080

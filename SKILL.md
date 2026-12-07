---
name: export-lead-miner
description: Build a sourced Excel list of 100 export leads (companies with contact details, segment and source link) for any exporter, product and target market. Use whenever the user wants to find buyers, distributors, importers, dealers, contractors or prospects abroad or in a region, mentions export leads, lead generation, data mining for export, market entry, "find companies in a country or state", a buyer database or an export prospect list, even if they do not say "skill" or "Excel". Also use when the user types "export-lead-miner".
---

# Export Lead Miner

Turn an exporter's website, product and segment, plus a target place, into a ranked Excel workbook of 100 companies, each with contact details, segment, reason for relevance and a source link.

Follow the four phases in order. Do not start searching until Phase 2 is confirmed.

## Phase 1: Intake (seller)

Ask for the three seller inputs. Website, product and segment are free text, so ask for the website first in plain words; do not use a tappable question for it.

1. **Company website.** If missing, ask for it. If the user has none, ask for a one-line company description instead.
2. **Product name.** Read the website (web_fetch) and list the product lines you find. Then use `ask_user_input_v0` so the user can tap the product line(s) to target, with an "Other" path via typing.
3. **Segment.** From the products, propose 3-4 likely customer segments (for example oil and gas, power, cement, water, construction, automotive) as tappable options, multi-select.

Check what is already inferable (from the website or the conversation) before asking. Never ask more than needed. Keep each message to one short question block.

## Phase 2: Target place and buyer profile

Ask for geography in narrowing steps, using tappable options where you can propose sensible choices:

1. Target **country** (typed, or tappable if the user gave a shortlist).
2. Target **region** within it (propose the main industrial regions).
3. Target **state / province / city** (optional; skip if the user wants whole-country).

Then write a **buyer profile** in a short message and ask the user to confirm or edit it. It must cover:
- **End users:** who consumes the product, by industry.
- **Channel partners:** distributors, dealers, importers, agents.
- **Contractors / EPC / service firms:** who buy for projects.
- Search keywords in English and the local language, plus any relevant industry codes (HS code, NAICS, NACE) as a hint only.
- Known restrictions: sanctions, export controls, import licences for that country. Search to check; tell the user plainly.

Do not proceed until the user confirms or says to go ahead.

## Phase 3: Research

Search broadly, in English and the local language. Work through source tiers and record the tier for every company. Run many separate searches (one per source type and per segment) rather than one big query. Dedupe by company name and domain as you go.

Tiers, in order of effort:
1. **Trade directories and associations:** national and regional industry bodies, chambers of commerce, B2B directories for that country.
2. **Trade shows:** exhibitor lists and visitor lists of recent and upcoming relevant exhibitions in or near the target place. Note show name, year and dates.
3. **Embassy / trade-promotion data:** the exporter's home-country embassy commercial wing, trade promotion council, and the target country's equivalents; business-matching or importer lists they publish.
4. **Government portals:** vendor registration, tender and procurement portals (these show who buys).
5. **Project news:** new plants, expansions, awarded contracts, maintenance shutdowns.
6. **Company websites:** use these last, to confirm and fill in address, phone, email and contact person. A company's own site outranks a directory for contact details.

If you reach fewer than 100 after the tiers above, widen in this order: neighbouring regions, adjacent segments, then channel partners who serve the segment. Say what you widened.

## Phase 4: Build the list and workbook

Aim for exactly 100 companies. If you cannot reach 100 honestly, deliver what you have and state the shortfall; never pad with invented or irrelevant companies.

### Accuracy rules (non-negotiable)
- Never invent or guess a phone number, email, name or address. Write "Not found".
- Every row has a source link and a source type (company website / directory / trade show / embassy / government / news).
- Flag stale listings, conflicting addresses, and signs a business has closed in "Check before use".
- Keep reported activity separate from assumed need in "Why relevant".
- State that contacts are untested unless someone has called or emailed them.
- Use business contact details found in public sources only. Do not collect private personal data. Remind the user that outreach rules such as GDPR and anti-spam laws differ by country.

### Columns (Companies tab)
Rank, Company, Type (end user / channel partner / contractor), Segment, Why relevant (one line, factual), Product fit (High / Medium / Low), Address, City, State/Region, Country, Phone, Email, Website, Contact person, Source tier, Source type, Source link, Contact completeness (Full / Partial / Name only), Check before use.

Rank by product fit first, then contact completeness, then ease of access. Label fit as a desk estimate.

### Workbook tabs
- **Start Here:** the inputs (seller, product, segment, place), counts by type and by fit, how many rows have phone and email, the shortfall if any, and the "contacts are untested" notice.
- **Companies:** the ranked 100, with filters and frozen header row.
- **Sources:** every source used, with tier, URL and what it contributed.
- **Market Notes:** trade shows with dates, embassy / trade-promotion contacts, sanctions and import notes, and a note on outreach law.

Before building the file, read `/mnt/skills/public/xlsx/SKILL.md` and follow it. Recalculate and confirm there are no formula errors. Save to `/mnt/user-data/outputs/` and present the file with `present_files`.

### Reply after delivery
Keep it short: counts (total, by type, rows with full contacts), what to approach first, the gaps to verify, and one suggested next step (for example, a second pass to fill missing emails, or outreach drafts per segment). Offer optional extras only on request: outreach email drafts, a trade show calendar, or de-duplicating against the user's existing customer list.

## Notes
- Search with mode "standard" first; use "extended" for niche or hard-to-find companies.
- Do not cite long text from sources; capture facts only.
- See `references/sources-checklist.md` for source ideas by region.

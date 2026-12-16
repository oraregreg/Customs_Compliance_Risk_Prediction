# Project Log: Customs Risk Predictive Project

## 2026-10-11: Data cleaning (raw 5,250 rows -> clean 4,746 rows)

Raw file: customs_clearance_data.csv (5,250 rows x 26 columns), never modified.
Cleaned file: customs_clean.csv (4,746 rows x 28 columns after step 10). Load with:
`pd.read_csv("customs_clean.csv", parse_dates=["entry_date", "accepted_date", "release_date"], dtype={"hs_code": str})`

### Cleaning steps

| # | Action | Result |
|---|---|---|
| 1 | Load raw, work on `df_clean = df.copy()` | 5,250 x 26 |
| 2 | Strip spaces on text columns | `port_of_entry` had leading spaces; now 12 distinct ports |
| 3 | Standardize case | `broker` had upper and lower variants: 12 -> 6 brokers. Did not title-case other columns (would damage USA/UAE/DRC) |
| 4 | Duplicates (after steps 2-3) | 0 found; `shipment_id` unique. The earlier project notes described 5% duplicates; this file has none |
| 5 | HS code: strip trailing "X" | 95 codes had 7 characters; repaired. All codes now 6 digits |
| 6 | Drop null `hs_code` / `country_origin` | 5,250 -> 4,840 (410 dropped; 8 rows were missing both) |
| 7 | Convert date columns to datetime | Done; range Sep 2025 - Sep 2026 |
| 8 | Weight artifact | 94 rows (1.9%) held one identical value (~130,837 kg); nothing between ~4,900 and it. Dropped with rule `weight_kg > 10,000`: 4,840 -> 4,746. Max weight now 4,999.99 |
| 9 | Release before acceptance | 179 rows. `release_date` set to NaT, rows kept. (Status: confirm applied and re-saved) |
| 10 | Derive `hs_chapter`, `hs_section` | 10 chapters, 8 of 21 sections present (VI, VII, XI, XIII, XV, XVI, XVII, XX). File now 4,746 x 28 |

### Evidence and reasoning
- country_origin missing: 24.8% slow vs 25.8% present, so missingness is unrelated to the target.
- Weight rows: dropped because the value is not a real measurement; loss is small.
- Release-before-acceptance rows: gaps are 1-5 whole hours; slow rate 15.6% vs ~26% overall, so
  not random. Dropping them would bias the data, so only `release_date` was blanked.
- Date order: 0 rows with accepted < entry.
- Chapters match products (30 pharmaceuticals, 39/40 plastics and rubber, 62 textiles, 70 glass,
  73 metals, 84/85 machinery and electrical, 87 vehicles, 94 furniture), so HS section is valid.

### Decisions kept as-is
- `MOMBASA` and `MOMBASA ICD` kept separate (seaport vs inland container depot).
- `entry_no` (333 repeats) and `container_number` (249 repeats) treated as legitimate.
- `NONE` in `fta_claimed` is a real category, not missing.
- Section is a coarser grouping of `product_desc` (49 products -> 8 sections); slow rate by
  section ranges ~20-28%, not yet tested for significance.

### Key findings
- Class balance: about 26% slow (Y), 74% not slow (N). Accuracy is a misleading metric here.
- LEAKAGE: `slow_clearance` is essentially "released more than 48 hours after entry"
  (N: 0-47 h, mean 23.5; Y: mean 82 h, max 120). `release_date` and anything derived from it
  are excluded from all feature sets.
- No `high_discrepancy` column exists; derive it from `declared_value_usd` vs `invoice_value_usd`.
- Licenses: 50 shipments required a license but did not obtain one; 0 obtained one they did not need.
- `restricted_party_pass`: 46 N (~1%), a rare class.
- 12 suppliers, no spelling variants; ChemCorp Industries and PlastiPack Ltd intact.

### Limitations
- Rows with missing HS code, origin or weight are removed, so a model never sees those cases.
- Cleaning steps are specific to this file; new files need inspection first.

## 2026-10-12: Feature and leakage decisions

Scoring moment: the declaration is lodged, before processing. Assumption: the data represents a
large e-commerce importer risk-profiling its own shipments.

- Leakage: `release_date` (the label is a >48h threshold on it); `accepted_date` (follows
  lodgement; AEO entries can be accepted and released together; entries can be rejected).
- Leakage by derivation: `duty_amount_usd` and `tax_amount_usd` are computed from value, probably
  invoice value (invoice-based rate had smaller spread: strong by hs_code, weak by product_desc).
  Excluded from both models.
- `hs_code`: 4,418 distinct values in 4,746 rows; first two digits map 1:1 to `product_desc`.
  Raw code not used. Use `product_desc` and `hs_section`.
- Each target has its own feature list: `invoice_value_usd` is excluded from the valuation model.
- `license_required` and `license_obtained` combine into one flag; assumes the licence is declared at entry.
- `broker_fee_usd` agreed before lodgement (weak feature). `restricted_party_pass` screened beforehand.
- Identifiers excluded; `entry_no` kept to group the train/test split.

### Open items
- Derive `high_discrepancy` and time features (RP1)
- CONVEYOR BELTS (ch 40) vs CONVEYOR BELT (ch 84): confirm distinct products (RP1)
- Slow rate of the dropped hs_code and weight rows (optional)
- Significance test of section differences (RP4)

## 2026-10-23: Plan for the course and project

Saved `Customs_Return_Point_Plan.md` in the project (return points RP1 to RP15 mapped to the
Portilla course order). Next return: RP1, after the Pandas section and its exercises.

## Concepts learned

- **Class imbalance:** Only about 26% of shipments are slow, and about 18% have a valuation
  discrepancy. A model that always says "not slow" is right 74% of the time and catches nothing,
  so accuracy is misleading. I judge models by precision, recall and AUPRC, and compare them with
  the base rate (a random model scores about 0.26 on AUPRC for delay), not with zero.

- **Data leakage:** Leakage is giving a model information it would not have when it makes the
  prediction. I found three kinds in this project. `slow_clearance` is defined by release time, so
  `release_date` is the label in disguise. `accepted_date` happens after lodgement and is tied to
  the outcome. Duty and tax are calculated from the invoice value, so they would leak the
  valuation target. A model with leaked columns scores very well in testing and fails in real
  use. I check every column by asking whether I would know it when the declaration is lodged.

- **Missing data is not always random:** Before dropping rows I compared the slow rate of
  missing and non-missing groups (24.8% vs 25.8% for country of origin). Similar rates mean that
  dropping the rows is safe. Different rates would mean the missingness carries information.

- **Artifacts vs outliers:** 94 weights shared one identical value. Real heavy cargo varies, so
  that was a data-entry artifact and not a genuine extreme. I removed it. A real outlier would
  need a different decision.

- **Derived features and their risks:** I built `license_missing` and `hs_section` from existing
  columns. A derived feature adds no new information, but it can make the signal clearer. It
  must be built only from columns known at the scoring moment.

- **Train/test split on time-ordered data (to confirm at RP6):** Shipments have dates, so the
  model should train on earlier shipments and be tested on later ones, as in real use. Shipments
  sharing an entry number must stay on the same side of the split.

- Time features from entry_date: entry_day_of_week (0=Mon), entry_month, entry_is_weekend (Sat/Sun).
- Used entry_date, not accepted_date: accepted_date follows lodgement, so it is not known at the
  scoring moment. The entry-to-acceptance gap is mostly importer/broker delay; kept for descriptive
  analysis (RP2), not as a feature. Definition of slow clearance unchanged.
- Entries spread evenly across days (13.4% to 15.3% each) and months (364 to 424 rows).
- Weekend: 1,290 rows (27.2%). Slow rate 30.3% vs 24.5% on weekdays (overall 26.1%).
  Saturday 30.9% and Sunday 29.7%, both above average. Weekdays 22.5% to 26.9%, probably noise.
- Month: slow rate 22.8% to 29.1%, no seasonal pattern at ~400 rows per month.
- Conclusion: entry_is_weekend is the useful time feature; day of week and month likely weak.
  Formal tests at RP4.

- license_missing: Y when license_required = Y and license_obtained = N. 50 rows (1.05%).
  Built two ways (apply function and boolean expression); identical results.
- Slow rate: 48.0% (24/50) when missing vs 25.8% otherwise. Strong but rare; small group means a
  wide margin of error (about ±12 points). Formal test at RP4.
- First attempt flagged 4,624 rows because the else branch caught shipments needing no licence.
  Fixed by flagging the specific risky case in the if. Lesson: put the case you care about in the
  if, not the safe cases.


  - high_discrepancy: derived from gap_pct = (invoice - declared) / invoice. Distribution has two
  clear groups: 3,890 rows between -5% and +5%, and 856 rows between 20% and 50%, with nothing
  between 5% and 20%. Threshold 10% (middle of the empty zone); counts identical for thresholds
  of 5%, 10%, 15% and 20%. Result: 856 Y (18.0%), 3,890 N.
- Negative gaps (over-declaration, 87 rows below -5%) treated as N: no revenue risk.
- gap_pct is part of the target definition and is excluded from all feature lists.

## 2026-10-25: RP1, feature engineering (customs_clean.csv -> customs_features.csv)

| Step | Action | Result |
|---|---|---|
| 1 | Load customs_clean.csv | (4746, 28); release_date 279 nulls (100 original + 179 blanked) |
| 2 | Time features from entry_date | entry_day_of_week, entry_month, entry_is_weekend. Weekend 1,290 rows (27.2%); 30.3% slow vs 24.5% weekday. Sat 30.9%, Sun 29.7%. Month 22.8% to 29.1%, no seasonal pattern |
| 3 | license_missing | 50 rows (1.05%); 48.0% slow vs 25.8%. First attempt flagged 4,624 rows (else branch caught shipments needing no licence); fixed by flagging the risky case in the if |
| 4 | high_discrepancy | gap_pct = (invoice - declared) / invoice. Two groups: 3,890 rows within -5% to +5%, 856 rows at 20% to 50%, nothing between. Threshold 10%; counts identical at 5/10/15/20%. 856 Y (18.0%), 3,890 N |
| 5 | CONVEYOR BELT(S) | Ch 84 vs ch 40, no overlap, classified separately in the real HS. Kept separate |
| 6 | Merged section names | 8 sections, 0 nulls |
| 7 | Group tables, Excel export | customs_summary.xlsx |
| 8 | Saved customs_features.csv | (4746, 35); reload verified |

Rules: gap_pct and the definition of high_discrepancy are excluded from every feature list.
accepted_date not used for time features: it follows lodgement. Definition of slow clearance unchanged.

Observations from group tables:
- Port is a strong driver of slow clearance: Alexandria, Mombasa, Lagos, Casablanca at 30-34% (about
  31% combined, 2,864 rows) vs 13-21% for the other eight (about 18%). Worth modeling.
- Port shows no clear pattern for discrepancy (14% to 23%); highest values on ~230 rows. Probably noise.
- Mombasa 30.7% vs Mombasa ICD 20.8%: supports keeping them separate.
- ___ (broker, section, origin: add yours)

Open: formal significance tests (RP4); weekend/month/licence effects to confirm.

## 2026-10-25: Repository
- Published to GitHub: oraregreg/Customs_Compliance_Risk_Prediction. Commit at each return point.


- Chart 1 comes first because the two targets are the business KPIs: how many consignments clear
outside the target time (26.1%), and how many show a large gap between declared and invoice value
(18.0%). It also shows the class imbalance: both are minorities, so accuracy would be misleading and
models are judged against these base rates.

- Chart 2 (02_gap_distribution.png): gap_pct has two separate groups. 3,890 shipments between about
  -5% and +5%, 856 between about 20% and 50%, and nothing between about 6% and 19%. Threshold of 10%
  sits in the empty zone, so the target is robust. A spike of about ___ shipments sits at exactly 50%
  (declared at half the invoice value). Consistent with deliberate or systematic under-declaration;
  the data shows the pattern, not the intent.
- Fixed: Seaborn FutureWarning (palette needs hue and legend=False); bar_label must loop over all
  containers when hue is used.

- Chart 3 (03_slow_rate_by_port.png): slow rate by port. Alexandria, Mombasa, Lagos and Casablanca
  (about 700 shipments each) run 30% to 34%, against 13% to 21% for the other eight; overall rate 26.1%.
  Port looks like a strong delay feature. Mombasa (30.7%) and Mombasa ICD (20.8%) differ by 10 points,
  supporting keeping them separate. Significance test pending (RP4).

- Chart 4 (04a, 04b, 04c): slow rate by broker, HS section and country of origin.
  Broker: about 19% (Agility) to 31% (Panalpina); DHL (largest, over 2,500 shipments) at 29%. 
  Section: narrow, about 20% to 28%; weak signal. Origin (29 countries after the case fix): about 17%
  (Kenya) to 32% (Vietnam); China, India, Turkey, Vietnam and Thailand all in the top ten.
  Group sizes vary widely, so small origins are not reliable. Associations only; overlap with port and
  broker to be separated by models. Tests at RP4.

- Chart 5 (05a to 05d): high_discrepancy rate (overall 18.0%) by broker, HS section, supplier, origin.
  Predicted broker would show the biggest spread; it was the smallest (~7 points). Origin has the widest
  spread (~17 points: China ~26% to South Korea ~9%), but the lowest bars rest on small groups.
  Section ~15 points (Base metals ~28%, Vehicles ~25%, Machinery ~20%, Plastics and rubber ~13%).
  Supplier ~13 points: PlastiPack ~26.5% and ChemCorp ~22% highest.
  China, Vietnam, Turkey and Thailand elevated; India near average (~17%) despite being high for delay.
  Port weak for discrepancy. Delay and discrepancy have different drivers, so each model gets its own
  feature list. Significance tests at RP4.

- Chart 6 (06_numeric_by_slow.png): weight, volume, declared value and broker fee by slow_clearance.
  Boxes overlap almost completely. Medians: weight 2,478 vs 2,516 kg; volume 10.2 vs 9.6 m3; broker fee
  $240 vs $237. Declared value shows a small shift ($72.4k vs $75.9k median; means $72.8k vs $76.6k,
  about 2.7 standard errors). Top-decile declared value: 28.4% slow vs 25.8% otherwise (about 1.3 standard
  errors, not convincing). Numeric features alone carry little signal for delay; categorical and flag
  features look stronger. Tests at RP4.

- Chart 7 (07_correlation_heatmap.png): numeric correlations. Declared value, invoice value and tax are
  near-collinear (0.96 to 0.98); duty 0.69 to 0.77 with them, consistent with an ad valorem regime where
  duty varies by tariff. Tax is slightly closer to declared (0.98) than invoice (0.96), so my earlier
  "invoice-based" reading is not supported; evidence is mixed. Weight, volume and broker fee are independent
  of everything. gap_pct is mechanically tied to value columns.
- Decisions: duty and tax stay out of both models (redundant with declared value). Open: test dropping
  invoice_value_usd or declared_value_usd from the delay model at RP8 (r = 0.96).

- Chart 8 (08_slow_rate_by_day.png): slow rate by day of entry. Saturday (~31%) and Sunday (~30%) are above
  the 26.1% average; weekdays 22% to 27%, within chance. Monday (~27%) is near average, not elevated like
  the weekend. Backlog hypothesis for Monday noted, untested. entry_is_weekend captures the signal; no
  separate weekday feature needed.

## 2026-11-04: RP2 complete (03_EDA.ipynb, images/)
Eight exploratory charts built from customs_features.csv. Main findings: port and weekend drive delay;
HS section, supplier and origin drive discrepancy; numeric features add little; value, tax and duty are
near-collinear. Corrected a cleaning flaw found through chart 4 (country_origin case variants).
Next: significance tests and feature shortlist (RP4).

## 2026-11-07: RP3, interactive charts and maps
Notebook: `03b_Interactive_Maps.ipynb`. Built with plotly.express only (Cufflinks skipped: dated
and often breaks with current pandas). plotly added to `environment.yml`.

### Charts built
- Chart 9: interactive slow rate by port, hover shows shipment count.
- Chart 10: origin choropleths for slow rate and discrepancy rate, shared colour scale 0 to 0.35 so
  the two maps are comparable.
- Chart 11: port map, bubble size = shipments, colour = slow rate.
- Chart 12: port volume vs slow rate scatter.
- Exported: `images/10_origin_discrepancy_map.html`, `images/12_port_volume_vs_slow.html` (plus PNGs).

### Data decisions
- ISO-3 lookup for the 29 origins. Checks: none unmapped, all codes 3 letters, no duplicates.
  Cross-checked against Plotly's gapminder codes; UAE (ARE) is not in that table, code taken from
  ISO 3166. Unmapped origins would vanish from a map silently, hence the assert.
- Port coordinates are approximate (city or port level). Source checked: [name the map source].
- MOMBASA ICD is a label in the data, not a physical site. For demonstration it is plotted at
  Mombasa Town; MOMBASA is plotted at Kilindini harbour. PORT ELIZABETH (now Gqeberha) keeps the
  dataset label so it matches the data.

### Findings (exploratory, not yet tested)
- Port: the four busiest ports (Alexandria, Mombasa, Lagos, Casablanca, about 700 shipments each)
  clear slowly 30% to 34% of the time. The other eight (about 200 to 260 each) run 13% to 21%.
  Spread about 21 points, wider than origin (about 15). Overall rate about 26%.
- Origin, discrepancy: 9% to 26% across 29 origins. Highest China (26%), Vietnam (22%),
  Turkey (22%), Thailand (21%), all about 390 shipments each. Lowest South Korea (9%), Uganda,
  Japan (about 12%). India is about average (17%).
- Origin, slow clearance: 17% to 32%. Highest Vietnam, India, China (31% to 32%); Ethiopia,
  Egypt, Uganda also high but on only 81 to 115 shipments each, so treat as leads.
- The two targets rank origins differently (e.g. Uganda high on slow, low on discrepancy), so
  delay risk and valuation risk are separate stories.

### Concepts learned
- px.bar, px.choropleth, px.scatter_geo, px.scatter; hover_data, range_color, size_max.
- Lookup via merge and a dictionary, with an assert to catch unmapped rows.
- Fixed colour scales for fair comparison; write_html with include_plotlyjs="cdn".
- Colours on a map show pattern only; exact values come from the table. I misread several
  countries from the colours on the first pass and corrected from the table.

### Open items for RP4
- Test whether busier ports are slower because of congestion or because of product or broker mix.
- Test origin differences properly (29 groups, small counts, chance extremes expected).
- Check whether origin effects survive once product section and broker are considered.
- Monday backlog hypothesis from chart 8 still untested.

- Port coordinates: looked up per city and compared with my initial values; all differences under
  0.05 degrees. Source: [name the site you used]. Mombasa at the port, Mombasa ICD at Mombasa Town
  for demonstration (the Nairobi Inland Container Depot was considered and rejected, because the
  label says Mombasa and it would sit on top of Nairobi). Nairobi at the airport-area point.


  ## RP4: Time patterns, significance tests and feature shortlist (2026-12-16)
Course point: Data Capstone, 911 Calls finished. Finance capstone skipped (optional per course; correlation heatmaps already covered at RP2).
Notebook: 03_EDA.ipynb
Input file: customs_features.csv, shape (4746, 35)
Output file: none; customs_features.csv unchanged (4746, 35). Figure: images/13_entry_time_heatmap.png
New columns or objects (in memory only, not saved):
- slow_flag, disc_flag: 0/1 versions of the targets, used for rates
- entry_hour: hour of entry_date (all 0)
- origin_high_risk: China, India, Turkey, Vietnam, Thailand; 1,991 rows
- declared_decile: declared_value_usd in 10 equal-count bins
- results: chi-square and effect-size table, 14 features x 2 targets
Targets and base rates: slow_clearance 26.1%, high_discrepancy 18.0%
Feature lists in use: unchanged from v1 (Return Point Plan section 2). Candidate addition for RP8: origin_high_risk.
Split and CV: not yet
Key numbers:
- entry_date is date only (all 00:00): no hour-of-day analysis possible.
- Chart 13 (day x month): 37 to 80 shipments per cell, mean 56.5; month slow rate 22.8% to 29.1%, within chance at ~400 per month.
- Bonferroni cut-off 0.05/28 = 0.0018 (0.05/32 after Analysis 15). All min expected counts >= 8.3.
- Delay, strong: port (p 3e-18, gap 20.8 pts), broker (8e-7, 11.9), high-risk origin (1e-7, 30.0% vs 23.2%), license_missing (7e-4, 48.0% vs 25.8%, n=50).
  Moderate: weekend (5e-5, 5.8). Weak: hs_section (0.046, 7.9), declared decile (0.027, 11.0).
  None: product_desc (0.11 despite a 24.4-pt gap), supplier, month, incoterm, fta, rpp, destination.
- Valuation, strong: hs_section (4e-14, 15.3), product_desc (8e-14, 30.4), supplier (8e-5, 13.4), high-risk origin (7e-8, 21.6% vs 15.5%).
  Weak: broker (0.007, 7.0), declared decile (0.0016, 9.7). Chance: weekend (0.026), day of week (0.037).
  None: port, month, fta, licence, rpp, destination, incoterm.
Decisions and reasons:
- entry_day_of_week is redundant with entry_is_weekend; prefer the weekend flag.
- Month shows no seasonality; expect it to add nothing.
- Section vs product: for delay neither carries signal (product gap is small-group noise); for valuation both are strong with near-equal p, section on 8 categories vs 49. Both go to RP8; lean hs_section.
- origin_high_risk is a domain risk list (also the generator's list), not discovered blind; present it that way in the README.
- Code approach changed 16 Dec 2026: Greg tries first, Claude supplies the working solution if needed (handover rule 1).
Leakage checks:
- Shortlist computed on all rows, including the future test period, so it is descriptive only. No features dropped from model lists on this basis; selection happens inside CV from RP7.
- Declared value vs high_discrepancy is partly mechanical (target defined from declared vs invoice).
Open items:
- Monthly trend line and README EDA section deferred to Final Assembly.
- Broker weaker than expected for discrepancy; check at RP8.
- Placeholders still open: RP0 step 9 status, RP1 "add yours", Chart 2 spike count, RP3 map source.
- environment.yml: add scipy (pin 1.17.1) and pin pandas 3.0.6.
Concepts learned:
- A p-value says whether a gap is likely to be chance; the gap itself says whether it matters. With 4,746 rows both are needed.
- Many small groups produce big gaps by luck (product_desc: 24 pts, not significant). Grouping a concentrated signal (high-risk origins) makes it clear.
- Running 28 tests means 1 or 2 pass by luck at 0.05; Bonferroni (0.05/number of tests) guards against that.
Commit: RP4: time heatmap, chi-square tests, feature shortlist
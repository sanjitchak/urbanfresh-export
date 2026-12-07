# UrbanFresh Export project handoff

## Current state

- Repository: `sanjitchak/urbanfresh-export`, default branch `main`
- Intended production domain: `https://urbanfreshrice.com/`
- Production site: `https://urbanfreshrice.com/`
- Deployment: GitHub Pages from `main`; HTTPS enforced
- Domestic website: `https://urbanfresh.in/`
- Search Console property: `sc-domain:urbanfreshrice.com`, verified
- Discovery automation: SEO-relevant pushes wait for the live sitemap and
  IndexNow key, submit and verify the sitemap in Search Console, then notify
  IndexNow
- Monitoring: weekly GitHub quality checks and a combined Monday 09:00 AM IST
  Search Console collector/read-only dual-domain monitor; the evidence-gated
  monthly optimizer remains active on the first Monday at 10:00 AM IST
- SEO audit baseline: 12 HTML pages and 58 tests passing as of 2026-09-12

## Open items

- Ubersuggest API verified the project active on December 7 with November 30
  readings. Some keywords remain unstable; do not infer confirmed non-ranking.
  The next scheduled December 7 refresh is not yet reflected.
- Performance evidence remains sparse. Wait for a full comparable 28-day
  period before making intent-led content changes beyond this technical repair.

## Change history

### 2026-12-07 — Monthly SEO evidence review

- Final GSC November 7–December 4 versus October 10–November 6: 35/16 query-visible impressions, zero clicks. US and UK have no reported rows in either period. UAE desktop 2/no prior row, mobile 1/no prior row. Non-India desktop 2/2, mobile 11/1; India desktop 9/6, mobile 13/7; no tablet rows. packing-container-logistics.html / rice container loading / UAE DESKTOP: 2 impressions at position 17.5, no prior row. export-documents.html / documents required for rice export from india / India MOBILE: 2/2 impressions, position 99/100.5. Private-label rice manufacturer and proof page have no reported query rows; private label rice / India DESKTOP previously had 1 impression at 89, absent now. No prior monthly content edit to revert. Both full 28-day windows available, but no page/query meets 100 impressions. Qualified leads unavailable. Reviewed deployment e6fe5e9b30af2dd45b560b7d62e2cfe44a5b7a11. No change - insufficient evidence. Next review 2027-01-04.
- Ubersuggest exact project verified active; November 30 rank readings and stored audit available. See ignored dated external-research.md for market-specific positions and unstable rows.
- Reporting only: one monthly-log row and this changelog. No content or discovery payload changed. Generator, local audit (30 domestic / 12 export pages), tests (52 domestic / 58 export), and diff check passed. Prepared for separate publication. Final commit, workflow, live verification and discovery results are recorded in ignored dated release-verification.md.

### 2026-11-02 — Monthly SEO review

- No change - insufficient evidence. Final GSC October 3–30 vs September 5–October 2: 17 vs 47 query-visible impressions, zero clicks. On private-label-rice.html, private label rice manufacturer had no current reported row; previously UK desktop 3 impressions at position 82, US desktop 1 at 87, UAE desktop 1 at 85. Private label rice / India desktop now has 1 impression at 89. US, UK and UAE have no current visible rows; previous desktop impressions 4, 12 and 8 respectively, plus 1 UAE mobile. Non-India desktop 3 vs 25 and mobile 1 vs 4; India desktop 4 vs 2 and mobile 9 vs 16. No tablet rows. No prior monthly edit to revert; proof-page repair has no measurable query sample. No page/query reached 100 impressions. Qualified leads unavailable. Reviewed deployed SHA 1cb2b7094e2084baac87cd24cabbbbc4169ae13c.
- Ubersuggest: Stored top-100 buckets: US 1/10, UK 3/10, UAE 2/10; India untracked. Project remains inactive; no fresh ranking or audit verified. Continue collecting first-party evidence.
- Reporting only: one monthly log row; detailed evidence and release status in ignored reports/seo-improver/2026-11-02/. No page or discovery payload changed. Generator, SEO audit, unit tests and diff check passed. Prepared for separate publication; workflow, live and submission results are recorded in the dated release-verification.md.


### 2026-10-05 — Monthly SEO review retained existing pages

- Decision: `No change - insufficient evidence`. GSC final September 5–October 2 versus August 8–September 4: 47/37 query-visible impressions, zero clicks. Exact private label rice manufacturer / private-label-rice.html / UK DESKTOP: 3/3 impressions, zero clicks, position 82/82; US DESKTOP 1/1 impressions, position 87/90; UAE DESKTOP 1/no prior row, position 85. US desktop 4/7, UK desktop 12/10, UAE desktop 8/6 and mobile 1/no prior row. Non-India desktop 25/27 and mobile 4/3; India desktop 2/4 and mobile 16/3. No tablet rows.
- Prior monthly review made no content change; retain existing pages. Sparse private-label and documentation/packing movements do not support a new experiment or rollback. Both full 28-day windows are available, but no page/query meets the 100-impression threshold. September 21 proof-page repair has only 12 days within the final-data window and no reported query rows, so its performance is not yet evaluable. Qualified leads/RFQs are unavailable, not zero.
- Stored US 1/10, UK 3/10, UAE 2/10 top 100 through September 26; audit 100/100 on 11 pages. Ubersuggest API reads succeeded, but projects are inactive due to user inactivity and rankings are stale; do not claim October refresh. Restore project freshness through account-owner review; this run
  did not reactivate projects, change settings or trigger audits.
- Appended exactly one domain/date row to `seo/monthly-log.csv` and saved
  separate first-party dimensions, monthly review and `external-research.md`
  under ignored `reports/seo-improver/2026-10-05/`.
- Reviewed deployed SHA `e4a1d500ec229b2d2b8ded7949a9599348b9b9cf`. No page, claim, layout,
  navigation, form, URL or discovery payload changed. Generator, 12-page
  audit, all 58 tests and `git diff --check` passed without generated drift.
  A separate `Monthly SEO:` reporting commit is prepared for publication.
  Final validation, push, workflow and live results are recorded in the dated
  ignored `release-verification.md`; unchanged discovery files are verified
  without resubmission. Next monthly review: 2026-11-02.

### 2026-09-21 — Proof-page content repair

- Added a source-grounded buyer checklist below the three existing videos on
  `client-proof.html`, addressing the low-text-content audit finding while
  preserving the video-first layout and equal-size client-loading players.
- Kept domestic and export copy distinct. Export links now guide buyers to the
  existing private-label, packing, documentation and residue-testing pages.
- Changed only the proof-page generator/output and its sitemap modification
  date. No unsupported shipment, capacity, certification or commercial claim
  was added. Ranking recovery and external audit-score recovery are unverified.
- Both SEO audits and all 52 domestic / 58 export tests passed. Rendered checks
  at 390 and 1440 px found no horizontal overflow and retained three players.
  The user approved publication and the existing discovery workflow.
  Release verification is recorded in the dated external SEO snapshot.


### 2026-09-12 — Client proof page simplified

- Removed the explanatory intro, hosting note, confidentiality paragraph and
  evidence-boundary copy from the client proof page.
- Reduced the page to a short title, the factory video and two clearly labelled
  client-loading videos.
- Set both loading players to matching two-column 16:9 cards on desktop, with
  the same single-column 16:9 treatment on mobile.

### 2026-09-12 — Factory and client-loading Wistia proof page

- Added a dedicated `client-proof.html` page with the existing factory video
  and owner-supplied 10 MT and 125 MT client-loading footage, all delivered as
  Wistia embeds rather than repository-hosted MP4 files.
- Linked the proof page from the homepage comparison and shared footer, added
  it to the keyword map and XML sitemap, and built responsive portrait and
  landscape player layouts.
- Recorded the supplied footage in `CONTENT-VERIFICATION.md` and kept the page
  limited to what the videos show; it does not infer buyer identity, product
  specification, destination, shipment route, terms or direct-versus-merchant
  export status.
- Rebuilt all generated pages and passed the 12-page SEO audit, all 58 tests
  and `git diff --check`.

### 2026-09-08 — Rajesh Industries legal name and complete mill address added

- Identified Rajesh Industries as the legal name under which the mill operates,
  while retaining UrbanFresh as the international customer-facing brand.
- Published the complete owner-supplied Karnal address in the shared footer,
  contact page and mill due-diligence page, and added `legalName` plus the exact
  address to Organization structured data on all generated pages.
- Updated `CONTENT-VERIFICATION.md` with the owner-confirmed legal name and
  address, then added regression coverage for visible and machine-readable use.
- Rebuilt all 11 pages and passed the SEO audit, all 55 tests and
  `git diff --check`. A 390 px headless Chrome contact-page render confirmed the
  expanded address remains readable in the mobile contact panel.
- Released website commit `0c2faf1` to `main`. GitHub Pages, SEO quality and
  discovery workflows succeeded; live homepage and contact-page bytes matched
  the repository and exposed the exact legal name, visible address and
  Organization structured data.

### 2026-09-07 — Wistia mill video added to the homepage hero

- Added owner-supplied Wistia media `lxjkrtdi02` as a muted, looping,
  cover-fit background behind the international homepage hero copy.
- Preserved the existing first-party mill photograph underneath the player so
  it remains the fallback before load, after a video failure and for users who
  prefer reduced motion. Loaded Wistia only on the homepage.
- Strengthened the responsive gradient overlay and kept the headline, copy and
  CTAs above the video. Real Chrome QA confirmed the player reached `playing`,
  retained zero horizontal overflow at a true 390 px viewport and rendered
  cleanly at 1440 px.
- Rebuilt all pages, passed the 11-page SEO audit, all 53 tests and
  `git diff --check`.

### 2026-09-07 — Monthly SEO review retained existing pages

- Decision: `No change - insufficient evidence`. Search Console final
  August 8–September 4 versus July 11–August 7 reported 37 versus
  8 query-visible impressions and zero clicks. No page/query sample
  reached the 100-impression threshold; prior changes remain unevaluable.
- Preserved separate country/device evidence: US desktop 7 versus 5, UK
  desktop 10 versus 1 and UAE desktop 6 versus 1 impressions. Non-India
  desktop is 27 versus 8 and mobile 3 versus 0; India desktop 4 and mobile 3
  have no prior rows. No tablet rows; every market has zero reported clicks.
  The July 25 launch falls inside the comparison window.
- Authenticated Ubersuggest API verified the exact domain project. Desktop
  top-100 counts are US 1/10, UK 4/10 and UAE 3/10 (September 5); audit
  100/100 on 10 pages. India is untracked in this project.
- Appended one review row to `seo/monthly-log.csv`; saved first-party exact
  dimensions, external API research and the decision in ignored
  `reports/seo-improver/2026-09-07/`. No content or discovery file changed.
- Generator, 11-page audit and all 51 tests passed with no generated drift.
  Reviewed deployed SHA `6237b08801f8ba5cac170aaf8ae6f2b04b1cc695`; its
  Pages, quality and discovery workflows succeeded. This reporting change is
  prepared for a separate `Monthly SEO:` commit; final push/live results are
  recorded in the dated ignored `release-verification.md`. Unchanged sitemap
  and IndexNow payloads are not resubmitted. Keep collecting comparable data.

### 2026-09-02 — U.S. FDA and export-friendly advantages added

- Expanded the homepage buyer-proof comparison with explicit U.S. FDA
  registration and export-friendly buyer-support rows on both UrbanFresh
  websites.
- Described U.S. FDA registration as an available mill record subject to
  current-copy and scope verification; did not use the misleading phrase
  `FDA approved`.
- Rebuilt all generated international pages and passed the 11-page SEO audit,
  all 51 tests and `git diff --check`.

### 2026-09-02 — Aggressive buyer-proof comparison added

- Added a prominent homepage section led by `Stop buying rice on promises. Buy
  against proof.` and a five-row UrbanFresh-versus-weak-offer comparison
  covering mill source, automation, specification, lot evidence and packing.
- Kept the sales language forceful without naming a competitor or inventing
  export history, laboratory, port, loading or compliance claims. Each contrast
  is tied to an existing UrbanFresh proof point or a clearly labelled weak-offer
  risk.
- Added a responsive desktop comparison table and mobile card treatment, bumped
  the shared stylesheet cache key and rebuilt all 11 generated pages.
- Added regression coverage and passed all 51 tests, the 11-page SEO audit and
  `git diff --check`. Browser QA at 320, 390, 768 and 1440 px confirmed five
  comparison rows, full-width mobile CTA, 50 px target height and no horizontal
  overflow.

### 2026-08-27 — Fully automated production facility claim added sitewide

- Added the owner-confirmed statement `Our production facility is fully
  automated.` to the shared footer so it appears on all 11 international HTML
  pages.
- Reinforced the claim in the shared top bar, homepage buyer proof and the
  About the mill page while preserving the international buyer-desk scope.
- Rebuilt all generated pages and refreshed sitemap modification dates. Added
  regression coverage that requires the exact statement on every rendered
  page.
- Passed all 49 tests, the 11-page SEO audit and `git diff --check`. Browser QA
  on the homepage and About page at 320, 390 and 1440 px found no horizontal
  overflow and confirmed the claim remained visible.
- Published commit `eb647d0`; Pages run `33058953661`, SEO quality run
  `33058955023` and Search Console/IndexNow run `33058954986` succeeded. A
  cache-busted production check confirmed the exact claim on all 11 live HTML
  routes.

### 2026-08-11 — Sitewide contrast and focus repair

- Applied the shared Impeccable interface-design guidance without changing the
  export site's distinct international buyer-desk composition.
- Replaced the bright WhatsApp floating-control green with accessible OKLCH
  normal and hover roles, and added a dual-color focus indicator that remains
  visible on both paper and dark surfaces.
- Audited all 29 domestic and 11 international pages at 320, 390, 768, 1070 and
  1440 px. Across 200 page/viewport cases there were no contrast failures,
  document overflow, clipped content, broken eager images, H1 errors or
  container-alignment drift; only intentionally hidden anti-spam fields were
  excluded from visible target/position checks.
- Rebuilt all 11 generated pages, bumped the stylesheet cache key, added
  regression assertions and passed all 47 export tests plus `git diff --check`.
- Published UI commit `9b3b0cd`; Pages run `31451487911`, SEO quality run
  `31451488065` and Search Console/IndexNow run `31451488061` succeeded. The
  cache-busted live homepage references `20260811-2`, and the production
  stylesheet matches the repository byte-for-byte.

### 2026-08-11 — Direct-email subject standardized

- Changed the prefilled subject on every direct email link to exactly
  `Rice quote`, with no domestic or international qualifier.
- Kept the RFQ form, WhatsApp actions, recipients and SMTP delivery unchanged.

### 2026-08-11 — Direct email added beside the international RFQ form

- Added `sanjit@urbanfreshrice.com` as a direct buyer contact in the top bar,
  contact panel, footer, mobile action bar and Organization structured data.
- Kept the structured international RFQ form as the primary enquiry path and
  retained WhatsApp as a secondary follow-up option. The secure form-delivery
  recipient and SMTP configuration were not changed.
- Updated the stylesheet cache key and normalized the mobile container
  calculation; browser QA at 390 px found no horizontal overflow.

### 2026-08-10 — Export indexing completed and collector consolidated

- Search Console URL Inspection reported all ten canonical sitemap pages
  indexed with no Google/user canonical conflict, robots block or meta-indexing
  block. The export-document and packing/container pages are no longer pending.
- The shared domestic LaunchAgent could not read the repositories from macOS's
  protected `Downloads` folder. The existing read-only Codex monitor now runs
  at Monday 09:00 and regenerates both Search Console reports before monitoring;
  the superseded LaunchAgent was disabled and both recovery packs were updated.
  No export content, claims or discovery files changed.

### 2026-08-08 — Canonical discovery signals repaired

- Audited all ten canonical sitemap URLs through the Search Console URL
  Inspection API. Eight were submitted and indexed with matching Google and
  user canonicals; the export-documents and packing pages were unknown to
  Google, with no robots, fetch or conflicting-canonical block reported.
- Confirmed the new email warning concerns `/index.html`, which correctly
  canonicalizes to `/`; the three other excluded examples are intentional
  HTTP and `www` redirects. Replaced all site-generated internal `index.html`
  links with `/` so the site stops reinforcing the duplicate homepage URL.
- Added prominent homepage links to the existing export-document checklist and
  packing/container planning pages without adding unsupported commercial or
  export claims.
- Extended the SEO audit and regression suite to reject future internal
  `index.html` home links. The generator, 11-page audit, PHP syntax, Composer
  validation, all 45 tests and `git diff --check` passed.
- Published commit `28edb67`; Pages run `31248130746`, SEO quality run
  `31248131421` and Search Console/IndexNow run `31248131372` succeeded. The
  homepage and both pending pages matched the repository byte-for-byte, and
  Search Console recorded the sitemap submission at
  `2026-08-08T08:20:11.026Z`.
- Google accepted priority-crawl requests for both pending canonical URLs, and
  the `Discovered – currently not indexed` validation started on 2026-08-08.
  Indexing remains a Google recrawl decision and is not yet claimed complete.

### 2026-08-03 — Monthly SEO review held for insufficient evidence

- Google Search Console's complete 2026-07-04 to 2026-07-31 period contained
  three impressions and no clicks, all United States desktop at average
  position 87. United Kingdom, United Arab Emirates, India and all other
  country/device combinations had no rows; the preceding 28-day comparison
  also had no rows.
- The exact `urbanfreshrice.com` Ubersuggest project estimated
  `private label rice manufacturer` at desktop positions 78 in the United
  States and 72 in both the United Kingdom and United Arab Emirates, plus
  `basmati rice residue testing` at 63 in the United Arab Emirates. The audit
  remained 100/100 across 11 successful pages. These estimates were kept
  separate from Search Console and mobile was not merged because mobile rank
  tracking is disabled in the project.
- Recorded one `No change - insufficient evidence` row in
  `seo/monthly-log.csv`. No page content, claim, URL, navigation, form, sitemap
  or IndexNow file changed, so no discovery resubmission is warranted. Reviewed
  production deployment `a069b2820dbdaac2e90ada21b4f89a30b77484d0`.
- Rebuilt the 11-page site and passed the SEO audit, all 44 tests and
  `git diff --check`. Continue collecting data until a full comparable period
  and meaningful market/page/query sample exist.

### 2026-07-29 — Dataset license guard mirrored from the domestic site

- Confirmed the international generator does not currently publish any
  `Dataset` entity, so no unsupported dataset or license claim was added.
- Extended the export SEO audit to reject any future Dataset structured data
  that omits an explicit license.
- Added regression coverage across every generated export-page graph so the
  guard remains enforced if structured data changes later.
- Rebuilt all 11 pages; the SEO audit, PHP syntax, Composer validation, all 44
  tests, dry-run sitemap and IndexNow checks, and `git diff --check` passed.
- Published commit `408898c`; Pages run `30447676986` and SEO quality run
  `30447678829` succeeded. The generated and live export pages remain free of
  Dataset claims, so no new license or commercial-use statement was published.

### 2026-07-29 — Shared SMTP mailer extended to the domestic website

- Extended the existing Hostinger PHP endpoint's fixed allowlist to accept the
  validated HTTPS origins for both `urbanfresh.in` and
  `urbanfreshrice.com`, without changing the private SMTP configuration.
- Added origin-specific domestic and international owner subjects, buyer
  wording, field labels and footer labels while preserving the same SMTP
  credential, owner recipient, buyer confirmation, validation, honeypot,
  rate-limit and escaping controls.
- Updated the public configuration template, deployment documentation and
  regression coverage. No SMTP password or private production configuration was
  added to Git.

### 2026-07-28 — SEO schedules backed up for hardware recovery

- Added a mirrored, secret-free recovery pack that inventories every domestic
  and international SEO schedule and preserves the exact Codex weekly-monitor
  and monthly-optimizer specifications with portable path placeholders.
- Documented clean-machine recovery, including the domestic repo's single
  two-domain macOS LaunchAgent, current-project Codex recreation, and the
  encrypted GitHub secret that must be restored separately after a repository
  transfer.
- Kept the existing Monday 09:00 IST technical checks cloud-hosted while
  excluding private Search Console report data and credentials from the
  repository. Added regression coverage for schedule completeness, path
  portability and credential exclusion.
- Existing active local and Codex schedules were preserved and not duplicated.
- Published the privacy-safe recovery state through commit `e9c7ece`; SEO
  quality run `30310976669` and Pages run `30310975852` succeeded. The current
  workflow list contains no cloud report uploader, and no export report run or
  artifact was created.

### 2026-07-26 — SEO generator and entity markup hardened

- Replaced rebuild-wide sitemap dates with stable per-page `lastmod` values:
  an existing date is retained when the generated HTML is unchanged and only a
  significant rendered-page change receives the current build date.
- Added image-sitemap entries for each page's primary photograph and additional
  visible content photography, while keeping the noindex thank-you page out of
  the sitemap.
- Connected Organization, WebSite, WebPage/ItemPage and primary-image entities
  with stable JSON-LD identifiers, and added BreadcrumbList data that matches
  the visible two-level breadcrumb trail.
- Removed the render-blocking Google Fonts CSS `@import` waterfall while
  retaining the same families and weights: generated pages now preconnect to
  the font origins and load the stylesheet directly from the document head.
  Each page also preloads its existing primary hero WebP so the
  CSS-background LCP candidate is discoverable before stylesheet processing.
- Added focused regression coverage for exact sitemap/indexable-page parity,
  real local image URLs, stable modification dates and the structured-data
  graph, plus font and primary-image discovery. Ignored generated SEO reports
  and the owner-supplied `Skill design/` reference folder.
- Added a public per-domain IndexNow verification key and guarded standard-
  library submitter. SEO-relevant deployments now wait for the live key, then
  notify IndexNow after the authenticated Google sitemap handoff. A separate
  weekly GitHub quality job rebuilds the site, rejects generated drift and runs
  the full audit/test suite.
- Preserved Search Console country and device dimensions in a separate
  `markets.csv` report so the United States, United Kingdom, United Arab
  Emirates, India and device results are no longer merged. Raised automatic
  content-opportunity thresholds to 100 impressions so weak samples cannot
  trigger page changes.
- Copied the already approved Search Console service-account configuration into
  the export repository's ignored `.env.local` with owner-only permissions.
  A live read-only API run verified access and correctly reported that the new
  property still has no performance rows; no credential was printed or added
  to Git.
- Rebuilt all 11 generated pages. The SEO audit, all 39 unit tests, Search
  Console and IndexNow dry-runs, rendered 390/1440 px checks, and
  `git diff --check` passed.
- Published commit `942d3ff`. GitHub Pages run `30185522913`, weekly-quality
  run `30185523405` and discovery run `30185523411` succeeded. The live sitemap
  matched the repository byte-for-byte, Search Console recorded the submission
  at `2026-07-26T03:03:15.685Z`, and IndexNow accepted all 10 canonical URLs
  with HTTP 202.

### 2026-07-26 — Desktop WhatsApp floating icon added

- Added an accessible circular WhatsApp icon to every international-site page,
  linked to the existing prefilled buyer-desk chat.
- Limited the floating control to desktop layouts so it cannot compete with the
  existing mobile bottom CTA.
- Rebuilt all 11 pages and verified the rendered 60 px control at desktop width;
  the SEO audit, all 24 unit tests and `git diff --check` passed.
- Published commit `511721e`; GitHub Pages deployment `30169553355` and Search
  Console sitemap workflow `30169553856` succeeded. Live desktop QA confirmed
  the new stylesheet, circular icon and prefilled international RFQ link.

### 2026-07-25 — RFQ owner recipient updated

- Set the permanent owner notification recipient for website RFQs to
  `sanjit@growonlinetoday.com`; buyer confirmation emails remain unchanged.
- Updated the private Hostinger production configuration while preserving the
  SMTP sender mailbox, and verified the configured recipient without exposing
  credentials.
- Sent labelled production test `RFQ-RECIPIENT-VERIFY-20260725`; the endpoint
  accepted both the owner notification and buyer confirmation.

### 2026-07-25 — International Search Console connection completed

- Verified `sc-domain:urbanfreshrice.com` in the owner's correct Google account,
  `sanjit@growonlinetoday.com` (`/u/2`), through Cloudflare Domain Connect.
- Granted `seo-improver@ricemill-search.iam.gserviceaccount.com` Full access to
  the international property without exposing the copied credential.
- Successfully completed workflow `30167153921`: it matched the live sitemap to
  the repository, verified Search Console access and submitted
  `https://urbanfreshrice.com/sitemap.xml`. Search Console recorded the
  submission at `2026-07-25T17:12:15.415Z`.
- Confirmed that the homepage is indexed and that Google accepted priority
  indexing requests for the 1121, 1509, private-label and quality-testing
  landing pages.
- Reconfirmed the completed Ubersuggest audit at 100 health with all 11 pages
  successful and no errors, warnings or recommendations. The project tracks 10
  export-intent keywords weekly across the United States, United Kingdom and
  United Arab Emirates; none currently rank in the top 100.
- Confirmed the active dual-domain SEO automation remains scheduled for the
  first Monday of every month at 10:00 Asia/Kolkata.

### 2026-07-25 — Hostinger SMTP RFQ confirmations added

- Deployed a dedicated PHP endpoint at
  `https://email.urbanfreshrice.com/submit.php` on Hostinger Business Web
  Hosting, with the mailbox credential stored outside `public_html` and outside
  Git.
- Added authenticated Hostinger SMTP delivery through PHPMailer: one complete
  lead notification goes to the UrbanFresh mailbox and one branded
  acknowledgement goes to the buyer.
- Restricted browser access to the UrbanFresh production origins and added
  required-field and email validation, output escaping, a honeypot, IP-based
  rate limiting, generic public errors and private server logging.
- Made the buyer's business email required, connected the form to the verified
  SMTP endpoint, and retained the existing Google Sheets write as a secondary
  lead record.
- Verified HTTPS and CORS, sent a labelled two-message SMTP test successfully,
  and refreshed Hostinger's domain status to confirm MX, SPF, DKIM and DMARC
  are all correct.
- Published commit `662663c`; the live RFQ form loaded the versioned email
  integration, completed a production browser submission and reached the
  thank-you page. Hostinger's private rate log separately confirmed that the
  browser request reached the PHP endpoint.
- Rebuilt all 11 generated pages and passed the SEO audit, PHP syntax check,
  Composer validation, all 23 unit tests and `git diff --check`.

### 2026-07-25 — WhatsApp button alignment corrected

- Gave shared pill buttons an explicit 1.1 line height and supported 700 weight
  so Source Sans 3 is optically centred within the 50 px control.
- Excluded `.button` elements from the generic card-link weight rule that was
  overriding the intended CTA typography on the thank-you page.
- Bumped the generated stylesheet URL to `20260725-5` and added regression
  coverage for both declarations.

### 2026-07-25 — Impeccable responsive UI hardening completed

- Used the owner-supplied `Skill design/impeccable-main` audit, adapt and polish
  guidance as the quality standard for a full-site interface review.
- Added `PRODUCT.md` so future design work keeps the international buyer,
  specification-first purpose, factual boundaries and WCAG 2.2 AA target.
- Fixed the 320 px homepage headline clipping and product-table overflow,
  replaced the fragile mobile-menu offset, and rebuilt the thank-you page with
  reusable responsive components.
- Standardised 44 px interaction targets, keyboard focus, reduced motion,
  mobile safe areas and zero-min-width grid behavior across the shared system.
- Removed the detector-flagged side-stripe notice pattern and replaced the
  generic Inter declaration with the established UrbanFresh Bitter and Source
  Sans 3 typography system from the domestic site.
- Added four responsive regression tests and recorded the full evidence in
  `reports/ui-audit-2026-07-25.md`.
- Passed the SEO audit, all 19 unit tests, `git diff --check` and a rendered
  matrix of all 11 pages at 320, 375, 768, 1070 and 1440 px. All 55 cases had
  zero horizontal overflow, clipped visible elements, broken eager images or
  visible interaction targets below 44 by 44 px.
- Published commit `0eaffdc`; GitHub Pages deployment `30165799066` succeeded.
  Live checks confirmed stylesheet version `20260725-4`, the 1070 px thank-you
  layout, 320 px homepage and product table, 1440 px specification page,
  responsive navigation and zero horizontal overflow.

### 2026-07-25 — Hero photography and international SEO loop completed

- Fixed every hero image reference to use a root-relative path. The original
  relative path was resolving under `/assets/css/` and returning no photograph.
- Moved the collapsed-navigation breakpoint to 1120 px so the 1070 px layout
  shown in the owner screenshot cannot horizontally overflow or clip the hero.
- Published commit `c4908c4`; GitHub Pages deployment `30165238813` succeeded.
  Browser QA at 1070 px confirmed the mill photograph, complete headline,
  hamburger navigation, zero horizontal overflow and the correct live image
  URL.
- Copied the existing `GSC_CREDENTIALS_JSON` GitHub secret into this repository
  without exposing its value. Workflow `30165239202` verified that the live
  sitemap matches the repository, then stopped safely because the service
  account can currently see only `sc-domain:urbanfresh.in`.
- Created the active Ubersuggest project for `urbanfreshrice.com`, tracking ten
  export-intent keywords in the United States, United Kingdom and United Arab
  Emirates. The first audit crawled all 11 pages with a 100 health score, zero
  errors, zero warnings and zero recommendations.
- Expanded the existing Codex monthly SEO automation into the active
  `UrbanFresh Dual-Domain Monthly SEO Loop`. It runs on the first Monday of each
  month at 10:00 Asia/Kolkata and evaluates, validates and publishes each domain
  independently using its own Search Console property and Ubersuggest project.
- Rebuilt the generated pages, passed the local SEO audit, all 15 unit tests and
  `git diff --check`.

### 2026-07-25 — Source-grounded export launch build completed

- Created a separate export-site repository following the two-domain plan.
- Added a specification-first site architecture, copied first-party mill
  photography and transferred the proven local SEO/Search Console tooling.
- Used the existing `urbanfresh` repository as the factual source and omitted
  unsupported lab, port, container-load, MOQ and lead-time claims.
- Confirmed through Verisign RDAP that `urbanfreshrice.com` was registered on
  2026-07-25 with Cloudflare nameservers.
- Published commit `e59cade`, enabled GitHub Pages, confirmed the custom-domain
  certificate, enforced HTTPS, and verified the live homepage, sitemap,
  `robots.txt` and social-preview image returned HTTP 200.
- Verified the reciprocal About-page hreflang and the domestic-site
  International Buyers links live.

## Standard verification commands

```bash
python3 scripts/build_site.py
python3 scripts/seo_audit.py
python3 -m unittest discover -s tests -v
git diff --check
python3 scripts/submit_sitemap.py --dry-run
```

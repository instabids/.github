# InstaBids Open Source

> InstaBids is an AI-run marketplace for homeowners and property managers: describe a home job once, by chat or through your own AI assistant, add photos, and contractors bid in writing on the same scope, compared apples to apples, with no phone calls or home visits before you pick.

Homeowners anywhere in the US can post a job; once you send it, InstaBids finds contractors to bid on it.

This organization hosts the open standards, pure-math residential sizing libraries, public-record open datasets, AI agent skills, and MIT framework starters maintained by **InstaBids Labs, Inc.** ([instabids.ai](https://instabids.ai)).

- **Canonical GitHub Pages Hub:** [instabids.github.io](https://instabids.github.io/) (all 34 live interactive sandboxes + searchable directory — 35 live GitHub Pages sites total)

---

## Open Standards & Validation

| Repository | Release | License | Description |
| --- | --- | --- | --- |
| [open-home-quote-standard](https://github.com/instabids/open-home-quote-standard) | `v1.22.0` | MIT & CC BY 4.0 | Open Home Quote Standard (OHQS) v1 — Draft 2020-12 JSON Schemas (`form`, `pack`, `crm-webhook`), RFC 0001, 250 bilingual U.S. residential scope packs (1036 questions), 250 live 5-module trade packs, 77 flagship city permit overlays across 45 states + DC / 63 cities, and MIT zero-dependency CRM import/export adapters + `ohqs-crm` CLI (`@ohqs/schema/adapters` & `ohqs_schema.adapters` for Jobber, Housecall Pro, ServiceTitan, Buildertrend, Contractor Foreman, Roofr & QuickBooks + Zapier webhook). |
| [ohqs-validate-action](https://github.com/instabids/ohqs-validate-action) | `v1.0.0` (`@v1`) | MIT & CC BY 4.0 | Zero-dependency GitHub Action and offline CLI for validating OHQS v1 bilingual forms and bid-sheet JSON exports in CI. |
| [ohqs-print-templates](https://github.com/instabids/ohqs-print-templates) | `v1.0.0` | MIT & CC BY 4.0 | Zero-dependency printable HTML/Print-CSS and Markdown sheets for homeowner 3-bid comparison, contractor scope & change orders, inspector defect-to-scope briefs, and HOA RFPs. |
| [ohqs-blind-bid-studio](https://github.com/instabids/ohqs-blind-bid-studio) | `v1.7.0` | MIT & CC BY 4.0 | Offline-first, zero-cookie client-side Blind-Bid & RFP Comparison Studio for all 95 OHQS v1.17.0 adaptive forms and 93 live 5-module packs comparing anonymous `Bidder A / B / C` proposals with light-job permit streamlining, automatic scope-mismatch flags, and 1-tap Send to Any Contractor PDF/Markdown/JSON/CSV exports. |
| [ohqs-bilingual-scope-wizard](https://github.com/instabids/ohqs-bilingual-scope-wizard) | `v1.11.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie client-side English/Spanish (`EN`/`ES`) Homeowner Scope & Permit Readiness Wizard powered by all 95 OHQS v1.17.0 adaptive bilingual forms and 77 flagship municipal city overlays across 45 states + DC (63 cities, incl. Phoenix AZ & Tampa FL) with light-job permit streamlining and 1-tap Send to Any Contractor PDF, Markdown, and JSON exports. |
| [ohqs-validator-studio](https://github.com/instabids/ohqs-validator-studio) | `v1.10.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie client-side OHQS `v1.17.0` Schema Validator & Linter Studio for all 95 adaptive forms, 93 live 5-module packs, and 77 flagship municipal city overlays across 45 states + DC / 63 cities (`265` bundled records) with RFC 0001 branching probes, JSON reports, and `ohqs-validate-action@v1` CI workflow generation. |
| [ohqs-scope-diff-studio](https://github.com/instabids/ohqs-scope-diff-studio) | `v1.9.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie client-side 3-Bid Line-Item Scope Diff & Permit Completeness Studio built on OHQS `v1.17.0` (`95` trade packs, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) comparing anonymous `Bid A / B / C` scopes with Markdown/JSON/PDF exports. |
| [ohqs-permit-packet-checklist](https://github.com/instabids/ohqs-permit-packet-checklist) | `v1.9.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie client-side City Permit Submittal Packet & Inspection Sequence Checklist built on OHQS `v1.17.0` (`77` published municipal overlays across `45` states + DC / `63` cities and `95` trade packs) with EN/ES summaries, SHA-256 capture digests, and Markdown/JSON/PDF exports. |
| [ohqs-home-energy-upgrade-planner](https://github.com/instabids/ohqs-home-energy-upgrade-planner) | `v1.8.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie client-side Home Electrification, HVAC & Water Heater Scope + Permit Readiness Planner combining deterministic pure-math sizing (BTU/tonnage, FHR, 240V panel amps) with OHQS `v1.17.0` (`95` packs, `77` municipal overlays across `45` states + DC / `63` cities) and Markdown/JSON/PDF exports. |
| [ohqs-contractor-closeout-kit](https://github.com/instabids/ohqs-contractor-closeout-kit) | `v1.7.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Home Remodel Punch-List, Final Inspection & Project Closeout Packet Builder powered by bundled OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with 1-tap Send to Any Contractor Print/PDF, Markdown, and JSON exports. |
| [ohqs-change-order-and-draw-schedule-studio](https://github.com/instabids/ohqs-change-order-and-draw-schedule-studio) | `v1.6.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Home Remodel Change-Order & Milestone Draw Schedule Studio powered by bundled OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with written scope deltas, photo-proof gates, and 1-tap Send to Any Contractor Print/PDF, Markdown, CSV, and JSON exports. |
| [ohqs-hoa-arc-3-bid-packet-studio](https://github.com/instabids/ohqs-hoa-arc-3-bid-packet-studio) | `v1.5.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side HOA / Condo ARC Three-Bid Compliance & Board Submittal Packet Studio powered by bundled OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with 3 identical scope-locked RFPs and 1-tap Send to Any Contractor Print/PDF, Markdown, and JSON exports. |
| [ohqs-home-inspection-to-bid-sheet-studio](https://github.com/instabids/ohqs-home-inspection-to-bid-sheet-studio) | `v1.5.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Home Inspection Finding-to-Contractor Bid-Sheet Converter Studio powered by OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `63` cities) producing trade-grouped anonymous 3-bid RFP packets with 1-tap Send to Any Contractor Print/PDF, Markdown, CSV, and JSON exports. |
| [ohqs-storm-and-insurance-claim-scope-studio](https://github.com/instabids/ohqs-storm-and-insurance-claim-scope-studio) | `v1.5.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Post-Storm & Insurance-Claim Damage Scope & Documentation Studio powered by OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `63` cities) with `§3.5` ground-level safe photo guidance and 1-tap Send to Any Contractor Print/PDF, Markdown, CSV, and JSON exports. |
| [ohqs-pre-listing-home-sale-repair-scope-studio](https://github.com/instabids/ohqs-pre-listing-home-sale-repair-scope-studio) | `v1.5.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Pre-Listing Home Sale Repair & Inspection-Prep Scope Studio powered by OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `63` cities) producing priority-tiered anonymous 3-bid contractor RFP packets with 1-tap Send to Any Contractor Print/PDF, Markdown, CSV, and JSON exports. |
| [ohqs-new-homeowner-90-day-scope-planner](https://github.com/instabids/ohqs-new-homeowner-90-day-scope-planner) | `v1.5.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side New Homeowner 90-Day Priority Maintenance & Bid-Scope Planner Studio organizing Days 1–30, 31–60, and 61–90 move-in priorities with OHQS `v1.17.0` (`95` adaptive trade packs, `93` 5-module packs, `77` municipal overlays across `63` cities) and 1-tap Send to Any Contractor anonymous 3-bid RFP exports in Print/PDF, Markdown, CSV, and JSON. |
| [ohqs-pool-and-outdoor-living-scope-studio](https://github.com/instabids/ohqs-pool-and-outdoor-living-scope-studio) | `v1.4.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Pool, Leak Detection, Lawn/Artificial Turf, Deck & Fence Adaptive Scope Studio powered by OHQS `v1.17.0` (`95` adaptive packs incl. Wave 20 Pool & Leak family, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities incl. Phoenix AZ & Tampa FL) with light-job permit streamlining, pure-math outdoor geometry, and 1-tap Send to Any Contractor PDF/MD/CSV/JSON exports. |
| [ohqs-adu-garage-and-exterior-envelope-scope-studio](https://github.com/instabids/ohqs-adu-garage-and-exterior-envelope-scope-studio) | `v1.3.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side ADU, Garage Conversion, Metal Roof, Spray Foam & French Drain Adaptive Scope Studio powered by OHQS `v1.17.0` (`95` adaptive packs incl. Wave 21–22, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with pure-math sizing and 1-tap Send to Any Contractor PDF/MD/CSV/JSON exports. |
| [ohqs-hardscape-irrigation-and-stucco-scope-studio](https://github.com/instabids/ohqs-hardscape-irrigation-and-stucco-scope-studio) | `v1.2.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Retaining Wall, Sprinkler/Irrigation, Stucco Repair & Exterior Hardscape Adaptive Scope Studio powered by OHQS `v1.17.0` (`95/95` published adaptive packs incl. Wave 23, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with pure-math sizing, light-job permit streamlining, and 1-tap Send to Any Contractor PDF/MD/CSV/JSON exports. |
| [ohqs-home-systems-upgrade-scope-studio](https://github.com/instabids/ohqs-home-systems-upgrade-scope-studio) | `v1.1.0` | MIT & CC BY 4.0 | Zero-dependency, zero-cookie, zero-fetch client-side Home Systems Upgrade Studio for Mini-Split HVAC, Tankless Water Heaters, Sump Pumps & Whole-House Rewire powered by OHQS `v1.17.0` (`95/95` published adaptive packs incl. Wave 24, `93` 5-module packs, `77` municipal overlays across `45` states + DC / `63` cities) with pure-math sizing, strict `§3.5` closed-panel/dry-footing safety, and 1-tap Send to Any Contractor PDF/MD/CSV/JSON exports. |
| [ohqs-embed-playground](https://github.com/instabids/ohqs-embed-playground) | `v1.3.0` | MIT | Interactive zero-cookie embed & shadcn/ui CLI snippet generator for all `305` live embeds (`229` calculators + `76` reference widgets) across HTML (`w.js`), shadcn CLI, React, Vue 3, Svelte 5, and Web Components (`credit="off"` default). |

## Open Data & AI Agent Ecosystem

| Repository | Release | License | Description |
| --- | --- | --- | --- |
| [open-home-datasets](https://github.com/instabids/open-home-datasets) | `v1.22.0` | CC BY 4.0 | U.S. residential home-project open datasets: 250 OHQS v1.22.0 adaptive scope packs, 250 live 5-module trade packs, 372 dated `.gov` references, 46-jurisdiction Census building permits, 77 published city overlays across 45 states + DC (63 cities), DuckDB/SQLite/Python query pack, `CITATION.cff`, Frictionless `datapackage.json`, and OpenAPI 3.0.3 catalog spec. |
| [us-home-permit-rules-atlas](https://github.com/instabids/us-home-permit-rules-atlas) | `v1.7.0` | MIT & CC BY 4.0 | Interactive U.S. Municipal Home Permit Rules Atlas exploring all 77 published flagship municipal overlays across 45 states + DC / 63 cities (incl. Phoenix AZ & Tampa FL) with 1-click CSV, JSON, and Markdown table exports. |
| [agent-skills](https://github.com/instabids/agent-skills) | `v1.3.21` | MIT | Pure-utility, zero-telemetry Agent Skills (`skills.sh`), Context7 manifest, and Cursor rules for home-project sizing calculators, OHQS v1.22.0 adaptive bilingual forms (250 packs / 77 overlays), and U.S. open data. |
| [ohqs-openapi-catalog](https://github.com/instabids/ohqs-openapi-catalog) | `v1.0.0` | MIT | Validated OpenAPI 3.1.0 specification (YAML & JSON), zero-key AI agent tool snippets (OpenAI Agents, Claude MCP, LangChain, CrewAI, `ai-plugin.json`), and static interactive explorer for 10 public read-only `GET` endpoints on `instabids.ai`. |
| [ohqs-ai-coding-rules](https://github.com/instabids/ohqs-ai-coding-rules) | `v1.0.1` | MIT | Universal drop-in AI coding-agent rules & prompt pack for Cursor, Claude Code, Windsurf, GitHub Copilot, Cline, Codex (`AGENTS.md`), and v0/Bolt/Lovable (`credit="off"` default). |

## Pure-Math Calculator Libraries, SDKs & Embeds

| Repository | Package / Release | License | Description |
| --- | --- | --- | --- |
| [home-calculators](https://github.com/instabids/home-calculators) | `@instabids/home-calculators@1.1.0` (npm) | MIT | Open-source SDK and zero-cookie embeddable widgets for U.S. home-project sizing calculators and OHQS bid-sheet embeds. |
| [home-project-calculators-js](https://github.com/instabids/home-project-calculators-js) | `v1.0.0` | MIT | Zero-dependency TypeScript/JavaScript (`ESM + CJS + .d.ts`) pure-math library of 36 residential trade geometry, sizing, and material-quantity calculators. |
| [home-project-calculators-py](https://github.com/instabids/home-project-calculators-py) | `v1.0.0` | MIT | Zero-dependency Python 3.10+ pure-math library and CLI of 36 residential trade geometry, sizing, and material-quantity calculators. |
| [home-project-calculators-go](https://github.com/instabids/home-project-calculators-go) | `v1.0.0` ([pkg.go.dev](https://pkg.go.dev/github.com/instabids/home-project-calculators-go)) | MIT | Zero-dependency Go 1.22+ pure-math library of 36 residential sizing calculators, CLI, and OHQS `v1.4.0` structs & offline validators. |
| [home-project-calculators-swift](https://github.com/instabids/home-project-calculators-swift) | `v1.0.0` (SwiftPM) | MIT | Zero-dependency Swift 5.9+ package of 36 pure-math residential sizing calculators and OHQS `v1.4.0` `Codable`/`Sendable` structs & offline validators. |
| [home-project-calculators-rs](https://github.com/instabids/home-project-calculators-rs) | `v1.0.0` (Cargo) | MIT | Zero-dependency `#![forbid(unsafe_code)]` Rust crate of 36 pure-math residential sizing calculators and OHQS `v1.5.0` offline structs & validators. |
| [home-project-calculators-php](https://github.com/instabids/home-project-calculators-php) | `v1.0.0` (PHP 8.2+) | MIT | Zero-dependency PHP 8.2+ PSR-4 library (`InstaBids\HomeCalculators`) of 36 pure-math residential sizing calculators and OHQS `v1.5.0` offline validators for WordPress & Laravel. |
| [home-project-calculators-dotnet](https://github.com/instabids/home-project-calculators-dotnet) | `v1.0.0` (.NET 8 / C#) | MIT | Zero-dependency C# / .NET 8 library (`InstaBids.HomeCalculators`) of 36 pure-math residential sizing calculators and OHQS `v1.5.0` offline records & validators for ASP.NET Core, Blazor & Azure. |
| [home-project-calculators-jvm](https://github.com/instabids/home-project-calculators-jvm) | `v1.0.0` (Java 21 / JVM) | MIT | Zero-dependency Java 21 / JVM library (`ai.instabids:home-project-calculators`) of 36 pure-math residential sizing calculators and OHQS `v1.5.0` offline records & validators for Spring Boot, Android & enterprise JVM. |
| [home-project-calculators-rb](https://github.com/instabids/home-project-calculators-rb) | `v1.0.0` (Ruby 3.2+) | MIT | Zero-dependency Ruby 3.2+ gem (`home_project_calculators`) of 36 pure-math residential sizing calculators and OHQS `v1.6.0` offline bilingual form, 5-module pack & `.gov` overlay validators for Rails, Sinatra & Shopify apps. |
| [home_project_calculators_dart](https://github.com/instabids/home_project_calculators_dart) | `v1.0.0` (Dart 3 / Flutter) | MIT | Zero-dependency Dart 3 / Flutter library (`home_project_calculators`) of 36 pure-math residential sizing calculators and OHQS `v1.6.0` offline validators for Flutter iOS, Android, Desktop & Web apps. |
| [home-project-calculators-kt](https://github.com/instabids/home-project-calculators-kt) | `v1.0.0` (Kotlin 2.1 / Android / JVM) | MIT | Zero-dependency Kotlin 2.1 library (`ai.instabids:home-project-calculators-kt`) of 36 pure-math residential sizing calculators and OHQS `v1.7.0` offline data classes & validators for Android, Ktor & JVM apps. |
| [home-project-calculators-cpp](https://github.com/instabids/home-project-calculators-cpp) | `v1.0.0` (C++20 Single-Header) | MIT | Zero-dependency C++20 single-header library (`include/instabids/home_project_calculators.hpp`) of 36 pure-math residential sizing calculators and OHQS `v1.8.0` offline validators with CMake `FetchContent` and GCC/Clang CI. |
| [home_project_calculators_ex](https://github.com/instabids/home_project_calculators_ex) | `v1.0.0` (Elixir / BEAM) | MIT | Zero-dependency Elixir library (`HomeProjectCalculators` & `HomeProjectCalculators.OHQS`) of 36 pure-math residential sizing calculators and OHQS `v1.9.0` offline validators for Elixir and Phoenix apps. |
| [home-calculators-r](https://github.com/instabids/home-calculators-r) | `v1.0.0` (R / Base R) | MIT | Zero-dependency CRAN-grade base-R package (`homecalculators`) of 36 pure-math residential sizing calculators and OHQS `v1.10.0` offline validators for R data-journalism, civic-tech, and academic workflows. |
| [home-calculators-julia](https://github.com/instabids/home-calculators-julia) | `v1.0.0` (Julia 1.10+) | MIT | Zero-dependency pure-Julia package (`HomeCalculators.jl`) of 36 pure-math residential sizing calculators and OHQS `v1.11.1` offline validators for scientific, engineering, and open-data workflows. |
| [home-calculators-zig](https://github.com/instabids/home-calculators-zig) | `v1.0.0` (Zig 0.13+) | MIT | Zero-dependency pure-Zig library (`home_calculators`) of 36 pure-math residential sizing calculators and OHQS `v1.11.1` offline validators with `§3.5` physical safety checks. |
| [home-calculators-scala](https://github.com/instabids/home-calculators-scala) | `v1.0.0` (Scala 3.6+) | MIT | Zero-dependency pure-Scala 3 library (`ai.instabids:home-calculators-scala`) of 36 pure-math residential sizing calculators and OHQS `v1.11.2` offline & `§3.5` physical-safety validators. |
| [home-calculators-lua](https://github.com/instabids/home-calculators-lua) | `v1.0.0` (Lua 5.4 / LuaJIT) | MIT | Zero-dependency pure-Lua 5.4 / LuaJIT library (`home-calculators` LuaRocks) of 36 pure-math residential sizing calculators and OHQS `v1.11.2` offline & `§3.5` physical-safety validators. |
| [home-calculators-c](https://github.com/instabids/home-calculators-c) | `v1.0.0` (C11 Single-Header) | MIT | Zero-dependency STB-style pure-C11 single-header library (`include/instabids/home_calculators.h`) of 36 pure-math residential sizing calculators and OHQS `v1.13.0` offline adaptive-field & `§3.5` physical-safety validators. |
| [home-calculators-fortran](https://github.com/instabids/home-calculators-fortran) | `v1.0.0` (Fortran 2018 / fpm) | MIT | Zero-dependency Modern Fortran 2018 (`fpm`) library (`src/home_calculators.f90`) of 36 pure-math residential sizing calculators and OHQS `v1.14.0` offline adaptive-field & EN/ES widened `§3.5` physical-safety validators. |
| [home-calculators-erlang](https://github.com/instabids/home-calculators-erlang) | `v1.0.0` (Erlang/OTP 27 / Rebar3) | MIT | Zero-dependency Erlang/OTP 27 (`Rebar3` / `EUnit`) library (`src/home_calculators.erl`) of 36 pure-math residential sizing calculators and OHQS `v1.15.0` offline adaptive-field & EN/ES widened `§3.5` physical-safety validators. |
| [home-calculators-nim](https://github.com/instabids/home-calculators-nim) | `v1.0.0` (Nim 2.2 / Nimble) | MIT | Zero-dependency Nim 2.2 (`Nimble`) library (`src/home_calculators.nim`) of 36 pure-math residential sizing calculators and OHQS `v1.16.0` offline adaptive-field, printable-ASCII & EN/ES widened `§3.5` physical-safety validators. |
| [ohqs-react](https://github.com/instabids/ohqs-react) | `v1.0.0` | MIT & CC BY 4.0 | Zero-dependency headless React 18/19 hooks & components (`useOhqsForm`, `useHomeCalculator`, `<OhqsScopeBuilder>`, `<InstabidsCalculatorEmbed>`) wrapping 47 OHQS v1 forms and 36 pure-math calculators. |
| [ohqs-vue](https://github.com/instabids/ohqs-vue) | `v1.0.0` | MIT & CC BY 4.0 | Zero-dependency headless Vue 3 composables & components (`useOhqsForm`, `useHomeCalculator`, `<OhqsScopeBuilder>`, `<InstabidsCalculatorEmbed>`) wrapping 47 OHQS v1 forms and 36 pure-math calculators. |
| [ohqs-svelte](https://github.com/instabids/ohqs-svelte) | `v1.0.0` | MIT & CC BY 4.0 | Zero-dependency headless Svelte 5 runes helpers & components (`createOhqsForm`, `createHomeCalculator`, `<OhqsScopeBuilder>`, `<InstabidsCalculatorEmbed>`) wrapping 47 OHQS v1 forms and 36 pure-math calculators. |
| [ohqs-web-components](https://github.com/instabids/ohqs-web-components) | `v1.0.0` | MIT & CC BY 4.0 | Zero-dependency Custom Elements v1 (`<instabids-calc-embed>` and `<ohqs-bid-sheet-embed>`) for Squarespace, Wix, Webflow, Shopify, and plain HTML. |
| [wordpress-home-calculators](https://github.com/instabids/wordpress-home-calculators) | `v1.0.0` | GPL-2.0-or-later | WordPress Gutenberg block and shortcode plugin for keyless, cookie-free sandboxed home-project calculators. |

## MIT Framework Starters & Civic Kits

| Repository | Stack | Description |
| --- | --- | --- |
| [contractor-starter-nextjs](https://github.com/instabids/contractor-starter-nextjs) | Next.js + Tailwind CSS | Residential contractor starter with keyless sizing calculators (`credit="off"` default) and 47 bilingual OHQS v1 scope forms. |
| [contractor-starter-vite](https://github.com/instabids/contractor-starter-vite) | Vite + React + TypeScript | Instant browser-remix starter for Bolt.new, Lovable, and StackBlitz with sizing calculators and OHQS v1 scope sheets. |
| [contractor-starter-astro](https://github.com/instabids/contractor-starter-astro) | Astro 5 | Static-first contractor starter theme with zero-cookie calculator embeds and bilingual OHQS v1 scope forms. |
| [contractor-starter-sveltekit](https://github.com/instabids/contractor-starter-sveltekit) | SvelteKit 2 + Svelte 5 | Static-export SvelteKit contractor starter with `<CalculatorEmbed>` (`credit="off"` default) and 47 bilingual OHQS v1 scope forms. |
| [contractor-starter-nuxt](https://github.com/instabids/contractor-starter-nuxt) | Nuxt 3 + Vue 3 | Static-generated Nuxt 3 + Vue 3 contractor starter with `<CalculatorEmbed>` (`credit="off"` default) and 47 bilingual OHQS v1 scope forms. |
| [hoa-3bid-portal-starter](https://github.com/instabids/hoa-3bid-portal-starter) | Next.js + Tailwind CSS | Standardized 3-bid RFP portal starter for HOA boards and property managers using OHQS v1 scope sheets and blind comparisons. |
| [realtor-inspector-starter-nextjs](https://github.com/instabids/realtor-inspector-starter-nextjs) | Next.js + Tailwind CSS | Inspection-to-scope portal for real estate teams and home inspectors with OHQS v1 forms and `.gov` permit-lookup links. |
| [disaster-recovery-homeowner-kit](https://github.com/instabids/disaster-recovery-homeowner-kit) | Astro 5 (Static) | Zero-paywall civic post-storm bid-sheet and municipal `.gov` permit-lookup kit built on OHQS v1. |

---

## Live Interactive GitHub Pages Sandboxes

- **OHQS v1.22.0 Interactive Explorer (250 adaptive forms · 250 5-module · 77 overlays / 63 cities · 1-tap Send to Any Contractor):** [instabids.github.io/open-home-quote-standard](https://instabids.github.io/open-home-quote-standard/)
- **Offline-First Blind-Bid & RFP Comparison Studio (95 adaptive forms · 93 5-module packs · Bidder A/B/C · 1-tap Send to Any Contractor PDF/MD):** [instabids.github.io/ohqs-blind-bid-studio](https://instabids.github.io/ohqs-blind-bid-studio/)
- **Bilingual EN/ES Scope & Permit Readiness Wizard (95 adaptive forms · 77 municipal overlays · 45 states + DC / 63 cities · 1-tap Send to Any Contractor PDF/MD):** [instabids.github.io/ohqs-bilingual-scope-wizard](https://instabids.github.io/ohqs-bilingual-scope-wizard/)
- **OHQS v1.17.0 Schema Validator & Linter Studio (265 bundled records · RFC 0001 probe · CI YAML):** [instabids.github.io/ohqs-validator-studio](https://instabids.github.io/ohqs-validator-studio/)
- **OHQS 3-Bid Scope Diff & Permit Completeness Studio (95 trade packs · 93 5-module packs · 77 municipal overlays · Bid A/B/C):** [instabids.github.io/ohqs-scope-diff-studio](https://instabids.github.io/ohqs-scope-diff-studio/)
- **OHQS City Permit Submittal Packet & Inspection Sequence Checklist (77 municipal overlays · 45 states + DC · 63 cities · 95 trade packs · EN/ES):** [instabids.github.io/ohqs-permit-packet-checklist](https://instabids.github.io/ohqs-permit-packet-checklist/)
- **OHQS Home Electrification, HVAC & Water Heater Upgrade Planner (BTU/tonnage, FHR, 240V amps · OHQS v1.17.0 · 95 packs · 77 overlays):** [instabids.github.io/ohqs-home-energy-upgrade-planner](https://instabids.github.io/ohqs-home-energy-upgrade-planner/)
- **OHQS Home Remodel Punch-List, Final Inspection & Project Closeout Kit (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · zero fetch):** [instabids.github.io/ohqs-contractor-closeout-kit](https://instabids.github.io/ohqs-contractor-closeout-kit/)
- **OHQS Home Remodel Change-Order & Milestone Draw Schedule Studio (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · 1-tap Send to Any Contractor):** [instabids.github.io/ohqs-change-order-and-draw-schedule-studio](https://instabids.github.io/ohqs-change-order-and-draw-schedule-studio/)
- **OHQS HOA / Condo ARC Three-Bid Compliance & Board Submittal Packet Studio (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · 3 identical RFPs):** [instabids.github.io/ohqs-hoa-arc-3-bid-packet-studio](https://instabids.github.io/ohqs-hoa-arc-3-bid-packet-studio/)
- **OHQS Home Inspection Finding-to-Contractor Bid-Sheet Converter Studio (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · trade-grouped 3-bid RFPs):** [instabids.github.io/ohqs-home-inspection-to-bid-sheet-studio](https://instabids.github.io/ohqs-home-inspection-to-bid-sheet-studio/)
- **OHQS Post-Storm & Insurance-Claim Damage Scope & Documentation Studio (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · §3.5 ground-level safe photos):** [instabids.github.io/ohqs-storm-and-insurance-claim-scope-studio](https://instabids.github.io/ohqs-storm-and-insurance-claim-scope-studio/)
- **OHQS Pre-Listing Home Sale Repair & Inspection-Prep Scope Studio (OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · §3.5 safe · anonymous 3-bid RFPs):** [instabids.github.io/ohqs-pre-listing-home-sale-repair-scope-studio](https://instabids.github.io/ohqs-pre-listing-home-sale-repair-scope-studio/)
- **OHQS New Homeowner 90-Day Priority Maintenance & Bid-Scope Planner Studio (Days 1–30/31–60/61–90 · OHQS v1.17.0 · 95 packs · 77 overlays / 63 cities · §3.5 safe):** [instabids.github.io/ohqs-new-homeowner-90-day-scope-planner](https://instabids.github.io/ohqs-new-homeowner-90-day-scope-planner/)
- **OHQS Pool, Leak & Outdoor Living Adaptive Scope Studio (OHQS v1.17.0 · 95 packs incl. Pool/Leak family · 77 municipal overlays / 63 cities · 1-tap Send to Any Contractor):** [instabids.github.io/ohqs-pool-and-outdoor-living-scope-studio](https://instabids.github.io/ohqs-pool-and-outdoor-living-scope-studio/)
- **OHQS ADU, Garage Conversion, Metal Roof & Drainage Scope Studio (OHQS v1.17.0 · 95 packs incl. Wave 21–22 · 77 municipal overlays / 63 cities · 1-tap Send to Any Contractor):** [instabids.github.io/ohqs-adu-garage-and-exterior-envelope-scope-studio](https://instabids.github.io/ohqs-adu-garage-and-exterior-envelope-scope-studio/)
- **OHQS Hardscape, Irrigation & Stucco Adaptive Scope Studio (OHQS v1.17.0 · 95/95 packs incl. Wave 23 · 77 municipal overlays / 63 cities · pure-math sizing · 1-tap Send to Any Contractor):** [instabids.github.io/ohqs-hardscape-irrigation-and-stucco-scope-studio](https://instabids.github.io/ohqs-hardscape-irrigation-and-stucco-scope-studio/)
- **OHQS Home Systems Upgrade Scope Studio (Mini-Split, Tankless, Sump Pump & Rewire · OHQS v1.17.0 · 95/95 packs incl. Wave 24 · 77 municipal overlays / 63 cities · strict §3.5 safety · 1-tap Send to Any Contractor):** [instabids.github.io/ohqs-home-systems-upgrade-scope-studio](https://instabids.github.io/ohqs-home-systems-upgrade-scope-studio/)
- **OHQS Embed & shadcn/ui Snippet Playground (305 live embeds: 229 calculators + 76 reference widgets · 11 registry items):** [instabids.github.io/ohqs-embed-playground](https://instabids.github.io/ohqs-embed-playground/)
- **U.S. Municipal Home Permit Rules Atlas (77 overlays · 45 states + DC · 63 cities · CSV/JSON/MD export):** [instabids.github.io/us-home-permit-rules-atlas](https://instabids.github.io/us-home-permit-rules-atlas/)
- **OHQS OpenAPI 3.1.0 & AI Agent Action Catalog (10 read-only GET endpoints · 5 agent SDK snippets):** [instabids.github.io/ohqs-openapi-catalog](https://instabids.github.io/ohqs-openapi-catalog/)
- **OHQS AI Coding Rules & Prompt Pack (7 IDE/agent targets):** [instabids.github.io/ohqs-ai-coding-rules](https://instabids.github.io/ohqs-ai-coding-rules/)
- **Pure-Math TypeScript/ESM Calculator Playground (36 calculators):** [instabids.github.io/home-project-calculators-js](https://instabids.github.io/home-project-calculators-js/)
- **Headless React 18/19 Hooks & Components Playground:** [instabids.github.io/ohqs-react](https://instabids.github.io/ohqs-react/)
- **Headless Vue 3 Composables & Components Playground:** [instabids.github.io/ohqs-vue](https://instabids.github.io/ohqs-vue/)
- **Headless Svelte 5 Runes & Components Playground:** [instabids.github.io/ohqs-svelte](https://instabids.github.io/ohqs-svelte/)
- **Printable Bid-Sheet & HOA Scope Studio:** [instabids.github.io/ohqs-print-templates](https://instabids.github.io/ohqs-print-templates/)
- **Framework-Agnostic Web Components Demo:** [instabids.github.io/ohqs-web-components](https://instabids.github.io/ohqs-web-components/)
- **Vite + React Contractor Starter Demo:** [instabids.github.io/contractor-starter-vite](https://instabids.github.io/contractor-starter-vite/)
- **Astro 5 Contractor Starter Demo:** [instabids.github.io/contractor-starter-astro](https://instabids.github.io/contractor-starter-astro/)
- **SvelteKit 2 Contractor Starter Demo:** [instabids.github.io/contractor-starter-sveltekit](https://instabids.github.io/contractor-starter-sveltekit/)
- **Nuxt 3 + Vue 3 Contractor Starter Demo:** [instabids.github.io/contractor-starter-nuxt](https://instabids.github.io/contractor-starter-nuxt/)
- **HOA 3-Bid RFP Portal Demo:** [instabids.github.io/hoa-3bid-portal-starter](https://instabids.github.io/hoa-3bid-portal-starter/)
- **Disaster Recovery Homeowner Kit Demo:** [instabids.github.io/disaster-recovery-homeowner-kit](https://instabids.github.io/disaster-recovery-homeowner-kit/)

---

## Quick Usage

Install the npm embed SDK:

```bash
npm install @instabids/home-calculators
```

Install Agent Skills via `skills.sh`:

```bash
npx skills add instabids/agent-skills
```

Validate OHQS v1 scope exports in GitHub Actions:

```yaml
- uses: instabids/ohqs-validate-action@v1
  with:
    path: ./scopes/roof-replacement.json
```

---

## Canonical Endpoints on `instabids.ai`

- **AI & Agent Overview (`llms.txt`), Open Data Index & Live Atom Feed:** [instabids.ai/llms.txt](https://instabids.ai/llms.txt) · [`data-index.json`](https://instabids.ai/us/data-index.json) (20 JSON + 20 CSV + 19 MCP + 7 embed endpoints) · [`feed.xml`](https://instabids.ai/us/feed.xml) (500 Atom entries + WebSub hub)
- **Developer Docs, Hosted MCP Server & oEmbed 1.0 Endpoint:** [instabids.ai/developers](https://instabids.ai/developers) · `https://instabids.ai/api/agent/public-mcp` · `https://instabids.ai/us/oembed`
- **Web Calculator Directory & JSON Index (229 calculators · 11 category sub-hubs · 76 reference widgets = 305 live embeds):** [instabids.ai/us/calculators](https://instabids.ai/us/calculators) · [`index.json`](https://instabids.ai/us/calculators/index.json)
- **Live shadcn/ui Registry (11 CLI-installable items):** [`instabids.ai/us/r/registry.json`](https://instabids.ai/us/r/registry.json) (`npx shadcn@latest add https://instabids.ai/us/r/concrete-calculator.json`)
- **Scope Checklists Hub & Coverage Matrix:** [instabids.ai/us/scope-checklists](https://instabids.ai/us/scope-checklists) · [`coverage`](https://instabids.ai/us/scope-checklists/coverage)
- **Interactive Scope & Change-Order Builders:** [Contractor Bid-Sheet Builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder) · [Contractor Written Scope & Change-Order Builder](https://instabids.ai/us/tools/contractor-written-scope-and-change-order-builder)
- **HOA & Civic Recovery Kits:** [HOA Three-Bid RFP & Scope Comparison Kit](https://instabids.ai/us/tools/hoa-three-bid-rfp-and-scope-comparison-kit) · [Disaster Recovery Bid & Permit Checklist](https://instabids.ai/us/disaster-recovery-contractor-bid-and-permit-checklist)
- **U.S. Building Permit Reference Hub & Property Managers Hub:** [instabids.ai/us/building-permits](https://instabids.ai/us/building-permits) · [instabids.ai/us/property-managers](https://instabids.ai/us/property-managers)
- **Open Research & Datasets:** [2027 U.S. Home Projects Study](https://instabids.ai/us/research/state-of-us-home-projects-2027) · [2027 U.S. Home Permit Complexity & Code-Cliff Index](https://instabids.ai/us/research/2027-us-home-permit-complexity-and-code-cliff-index)

## Open-Source & Product Boundaries

- **Pure physical geometry & structured scope only:** Every open calculator and schema computes physical dimensions, engineering sizing, material quantities, and structured scope fields — never invented dollar prices or cost estimates.
- **Zero telemetry & attribution off by default:** Embeds and starter templates ship with `credit="off"`, zero cookies, zero analytics, and zero required API keys.
- **Pre-pick anonymity & open standards:** OHQS v1 separates project scope from contractor identity until a homeowner chooses a bidder, keeping all public-record references strictly informational.
- **Interoperability notice:** Third-party product names (Jobber, Housecall Pro, ServiceTitan, Buildertrend, Contractor Foreman, Roofr, QuickBooks, Zapier, Make, n8n) are trademarks of their respective owners referenced solely for U.S. open CSV/JSON scope interoperability. InstaBids Labs, Inc. is not affiliated with, endorsed by, or sponsored by any listed vendor.

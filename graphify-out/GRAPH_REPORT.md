# Graph Report - Andrew-Langeveldt-New  (2026-12-06)

## Corpus Check
- 144 files · ~225,376 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 2, .example 1, .zip 1)

## Summary
- 946 nodes · 2120 edges · 41 communities (37 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.82)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- App Shell & Consent
- Family Tree Kinship Logic
- CRM Seed Data
- Package Dependencies
- CRM Domain Types
- Timetable Scheduling
- NOC Page & UI Buttons
- EDC Clinical Data Capture
- Lead Inbox & Visitor Insights
- ERP Accounting Types
- DBA Monitoring Page
- Retail POS Page
- ERP Seed Data
- Helpdesk Page
- Billing Helpers & Modals
- Demo Coverage Docs
- Project Detail & Gallery
- ERP Accounting Page
- CV & About Content
- Contact & Payment Form
- Portfolio Home Sections
- TS Config App
- TS Config Node
- Chat Function (Netlify)
- Payment Function (Netlify)
- Age Orbit Component
- Quote Calculations
- CRM Reply Function
- Chat Widget
- UI Kit Primitives
- Dashboard Layout Widgets
- ERP Data Fetchers & RNG
- Analytics Tracking Function
- Coach Calendar Dashboard
- Lima Page
- Terminal Component
- Avatar Fallbacks
- TS Config Root

## God Nodes (most connected - your core abstractions)
1. `cx()` - 63 edges
2. `CrmPage()` - 44 edges
3. `react` - 37 edges
4. `lucide-react` - 33 edges
5. `StatusTag()` - 31 edges
6. `DemoShell()` - 28 edges
7. `App()` - 25 edges
8. `Panel()` - 25 edges
9. `ErpPage()` - 25 edges
10. `Masthead()` - 23 edges

## Surprising Connections (you probably didn't know these)
- `robots.txt Crawl Rules` --conceptually_related_to--> `Andrew Langeveldt Portfolio Site`  [INFERRED]
  public/robots.txt → SETUP.md
- `Inline Theme Toggle (localStorage)` --semantically_similar_to--> `CRM localStorage Persistence`  [INFERRED] [semantically similar]
  index.html → DEMO-COVERAGE.md
- `SPA Entry (#root + main.tsx)` --conceptually_related_to--> `Andrew Langeveldt Portfolio Site`  [INFERRED]
  index.html → SETUP.md
- `Schema.org Person JSON-LD` --references--> `Andrew Langeveldt Portfolio Site`  [INFERRED]
  index.html → SETUP.md
- `App()` --calls--> `ChatWidget()`  [EXTRACTED]
  src/App.tsx → src/components/ChatWidget.tsx

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **ERP Double-Entry Accounting Backbone** — demo_coverage_general_ledger, demo_coverage_order_to_cash, demo_coverage_procure_to_pay, demo_coverage_perpetual_stock_ledger, demo_coverage_manufacturing, demo_coverage_payroll_run [EXTRACTED 0.95]
- **Supabase-Backed Portfolio Features** — setup_supabase_backend, setup_owner_rearranging, setup_contact_form, setup_rls [EXTRACTED 0.90]

## Communities (41 total, 4 thin omitted)

### Community 0 - "App Shell & Consent"
Cohesion: 0.06
Nodes (63): react-dom, App(), Consent, CookieBanner(), DemoShell(), fieldLabel, Masthead(), TabNav() (+55 more)

### Community 1 - "Family Tree Kinship Logic"
Cohesion: 0.07
Nodes (60): Footer(), ancestorDistances(), ancestorLabel(), ancestorStepWord(), auntUncleLabel(), bloodLabel(), buildKin(), buildLayout() (+52 more)

### Community 2 - "CRM Seed Data"
Cohesion: 0.03
Nodes (61): Activity, ACTIVITY_TYPES, ActivityType, Automation, buildCrmData(), CASE_STATUSES, CASE_TYPES, COMPANIES (+53 more)

### Community 3 - "Package Dependencies"
Cohesion: 0.05
Nodes (45): dependencies, lucide-react, react, react-dom, react-router-dom, @supabase/supabase-js, devDependencies, autoprefixer (+37 more)

### Community 4 - "CRM Domain Types"
Cohesion: 0.05
Nodes (44): Campaign, caseSla, CaseStatus, Deal, LOST_REASONS, QuoteLine, Status, STATUSES (+36 more)

### Community 5 - "Timetable Scheduling"
Cohesion: 0.10
Nodes (41): ALLOWED_STARTS, ConflictType, DAY_SHORT, DAYS, detectConflicts(), DURATIONS, durToHeight(), FACULTY_COLOURS (+33 more)

### Community 6 - "NOC Page & UI Buttons"
Cohesion: 0.07
Nodes (38): AccentButton(), GhostButton(), toneText(), ScriptTab(), QueriesTab(), agoMin(), applyIncidents(), Beat (+30 more)

### Community 7 - "EDC Clinical Data Capture"
Cohesion: 0.07
Nodes (36): Arm, ARMS, AuditEntry, buildSubjects(), checkField(), CheckLevel, CRF_FIELDS, CrfTab() (+28 more)

### Community 8 - "Lead Inbox & Visitor Insights"
Cohesion: 0.12
Nodes (30): Lead, LeadInbox(), when(), OwnerBar(), BarList(), browserOf(), delta(), DeltaChip() (+22 more)

### Community 9 - "ERP Accounting Types"
Cohesion: 0.06
Nodes (33): AcctType, DEPARTMENTS, DocStamp, ErpData, GLEntry, GLLine, OrderLine, PayrollRun (+25 more)

### Community 10 - "DBA Monitoring Page"
Cohesion: 0.09
Nodes (30): Meter(), BACKUP_JOBS, BACKUP_STATUS, BackupJob, GaugeTile(), HealthTab(), INSTANCE, pctTone() (+22 more)

### Community 11 - "Retail POS Page"
Cohesion: 0.08
Nodes (29): CARD_TXNS, CartLine, CASH_TXNS, CATEGORIES, DAY_REVENUE, DAY_TXNS, HOURLY_SALES, HOURS (+21 more)

### Community 12 - "ERP Seed Data"
Cohesion: 0.07
Nodes (29): Account, accountBalances(), accountTypes(), Asset, ASSET_NAMES, BomLine, Customer, CUSTOMER_GROUPS (+21 more)

### Community 13 - "Helpdesk Page"
Cohesion: 0.10
Nodes (27): AGENTS, Asset, ASSET_ICON, ASSET_TONE, ASSETS, AssetStatus, Category, fmtMin() (+19 more)

### Community 14 - "Billing Helpers & Modals"
Cohesion: 0.14
Nodes (27): avatarFor(), bookPrice(), invoiceTotal(), money(), AddContactModal(), ApiCredit(), Avatar(), BlueprintModal() (+19 more)

### Community 15 - "Demo Coverage Docs"
Cohesion: 0.10
Nodes (25): CRM Demo (/crm), Deal Pipeline with Weighted Forecast, ERP Demo (/erp), Live Double-Entry General Ledger, Lead One-Click Conversion, CRM localStorage Persistence, Manufacturing (BOM + Routing), mulberry32 Seeded Data (DummyJSON/randomuser/DiceBear) (+17 more)

### Community 16 - "Project Detail & Gallery"
Cohesion: 0.18
Nodes (20): ProjectDetail(), Props, ProjectGallery(), Props, categories, categoryIcon, Projects(), useAuth() (+12 more)

### Community 17 - "ERP Accounting Page"
Cohesion: 0.25
Nodes (24): cx(), StatusTag(), money(), opCostPerUnit(), orderTotal(), Accounting(), ApiCredit(), Assets() (+16 more)

### Community 18 - "CV & About Content"
Cohesion: 0.16
Nodes (14): lucide-react, coursework, focusAreas, profile, Reference, references, SkillGroup, skillGroups (+6 more)

### Community 19 - "Contact & Payment Form"
Cohesion: 0.17
Nodes (15): @supabase/supabase-js, Contact(), ContactForm(), PAY_CURRENCIES, PaymentCard(), socialIcon, AuthContext, AuthValue (+7 more)

### Community 20 - "Portfolio Home Sections"
Cohesion: 0.19
Nodes (14): react, About(), Education(), Hero(), MobileCTA(), links, Navbar(), References() (+6 more)

### Community 21 - "TS Config App"
Cohesion: 0.10
Nodes (19): compilerOptions, allowImportingTsExtensions, baseUrl, isolatedModules, jsx, lib, module, moduleDetection (+11 more)

### Community 22 - "TS Config Node"
Cohesion: 0.12
Nodes (15): compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module, moduleDetection, moduleResolution, noEmit (+7 more)

### Community 23 - "Chat Function (Netlify)"
Cohesion: 0.15
Nodes (8): buildSystemPrompt(), ChatMessage, currentAge(), OpenResult, ProviderConfig, ProviderName, PROVIDERS, Role

### Community 24 - "Payment Function (Netlify)"
Cohesion: 0.30
Nodes (11): ALLOWED_CURRENCIES, DEFAULT_CURRENCY, handleCreate(), handleVerify(), jsonResponse(), PAY_HOST, Payload, postXml() (+3 more)

### Community 25 - "Age Orbit Component"
Cohesion: 0.20
Nodes (11): AgeOrbit(), BIRTH_MS, Breakdown, compute(), Frames, HALO, Key, pad() (+3 more)

### Community 26 - "Quote Calculations"
Cohesion: 0.27
Nodes (12): lineNet(), quoteGrand(), quoteSubtotal(), quoteTax(), Campaigns(), fmtDate(), LineTable(), Meter() (+4 more)

### Community 27 - "CRM Reply Function"
Cohesion: 0.22
Nodes (9): Body, callProvider(), FnContext, json(), Msg, ProviderConfig, ProviderName, PROVIDERS (+1 more)

### Community 28 - "Chat Widget"
Cohesion: 0.20
Nodes (9): react-router-dom, ChatWidget(), Dot(), GREETING, Msg, Provider, Role, credentials (+1 more)

### Community 29 - "UI Kit Primitives"
Cohesion: 0.20
Nodes (7): BtnProps, Fact, TabDef, Tone, TONE_BAR, TONE_FILL, TONE_TEXT

### Community 30 - "Dashboard Layout Widgets"
Cohesion: 0.38
Nodes (10): Panel(), Section(), Stat(), BackupTab(), OverviewTab(), DashboardTab(), LatencyTab(), InventoryTab() (+2 more)

### Community 31 - "ERP Data Fetchers & RNG"
Cohesion: 0.22
Nodes (9): buildErpData(), fetchErpData(), fetchPeople(), fetchProducts(), logoFor(), mulberry32(), pick(), pickN() (+1 more)

### Community 32 - "Analytics Tracking Function"
Cohesion: 0.29
Nodes (3): FnContext, json(), readTotal()

### Community 33 - "Coach Calendar Dashboard"
Cohesion: 0.29
Nodes (8): CalendarView(), coachReply(), Dashboard(), fmtDay(), fmtTime(), inboundReaction(), InboxView(), suggestReplies()

### Community 34 - "Lima Page"
Cohesion: 0.25
Nodes (7): checkQuestions, faqs, frameworks, PHOTO, principals, ReadinessCheck(), services

### Community 35 - "Terminal Component"
Cohesion: 0.33
Nodes (6): COMMANDS, darkTokens, Line, run(), TermLink(), education

### Community 36 - "Avatar Fallbacks"
Cohesion: 0.67
Nodes (3): avatarFor(), FALLBACK_PEOPLE, Avatar()

## Knowledge Gaps
- **17 isolated node(s):** `@types/react`, `@types/react-dom`, `autoprefixer`, `eslint`, `postcss` (+12 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 394 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `Portfolio Home Sections` to `App Shell & Consent`, `Family Tree Kinship Logic`, `Package Dependencies`, `CRM Domain Types`, `Timetable Scheduling`, `NOC Page & UI Buttons`, `EDC Clinical Data Capture`, `Lead Inbox & Visitor Insights`, `ERP Accounting Types`, `DBA Monitoring Page`, `Retail POS Page`, `Helpdesk Page`, `Project Detail & Gallery`, `CV & About Content`, `Contact & Payment Form`, `Age Orbit Component`, `Chat Widget`, `UI Kit Primitives`, `Lima Page`, `Terminal Component`?**
  _High betweenness centrality (0.180) - this node is a cross-community bridge._
- **What connects `@types/react`, `@types/react-dom`, `autoprefixer` to the rest of the system?**
  _17 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `App Shell & Consent` be split into smaller, more focused modules?**
  _Cohesion score 0.06140350877192982 - nodes in this community are weakly interconnected._
- **Why does `lucide-react` connect `CV & About Content` to `App Shell & Consent`, `Family Tree Kinship Logic`, `Lima Page`, `Package Dependencies`, `CRM Domain Types`, `Timetable Scheduling`, `NOC Page & UI Buttons`, `EDC Clinical Data Capture`, `Lead Inbox & Visitor Insights`, `ERP Accounting Types`, `DBA Monitoring Page`, `Retail POS Page`, `Helpdesk Page`, `Project Detail & Gallery`, `Contact & Payment Form`, `Portfolio Home Sections`, `Chat Widget`, `UI Kit Primitives`?**
  _High betweenness centrality (0.146) - this node is a cross-community bridge._
- **Should `Family Tree Kinship Logic` be split into smaller, more focused modules?**
  _Cohesion score 0.06768905341089371 - nodes in this community are weakly interconnected._
- **Why does `cx()` connect `ERP Accounting Page` to `App Shell & Consent`, `CRM Domain Types`, `Timetable Scheduling`, `NOC Page & UI Buttons`, `EDC Clinical Data Capture`, `ERP Accounting Types`, `DBA Monitoring Page`, `Retail POS Page`, `Helpdesk Page`, `Billing Helpers & Modals`, `UI Kit Primitives`, `Dashboard Layout Widgets`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._
- **Should `CRM Seed Data` be split into smaller, more focused modules?**
  _Cohesion score 0.034902168164992066 - nodes in this community are weakly interconnected._
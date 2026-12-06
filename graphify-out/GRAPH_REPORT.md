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
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37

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
- **Supabase-Backed Portfolio Features** — setup_supabase_backend, setup_owner_rearranging, setup_contact_form, setup_rls [EXTRACTED 0.90]
- **ERP Double-Entry Accounting Backbone** — demo_coverage_general_ledger, demo_coverage_order_to_cash, demo_coverage_procure_to_pay, demo_coverage_perpetual_stock_ledger, demo_coverage_manufacturing, demo_coverage_payroll_run [EXTRACTED 0.95]

## Communities (41 total, 4 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (63): react-dom, App(), Consent, CookieBanner(), DemoShell(), fieldLabel, Masthead(), TabNav() (+55 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (60): Footer(), ancestorDistances(), ancestorLabel(), ancestorStepWord(), auntUncleLabel(), bloodLabel(), buildKin(), buildLayout() (+52 more)

### Community 2 - "Community 2"
Cohesion: 0.03
Nodes (61): Activity, ACTIVITY_TYPES, ActivityType, Automation, buildCrmData(), CASE_STATUSES, CASE_TYPES, COMPANIES (+53 more)

### Community 3 - "Community 3"
Cohesion: 0.05
Nodes (45): dependencies, lucide-react, react, react-dom, react-router-dom, @supabase/supabase-js, devDependencies, autoprefixer (+37 more)

### Community 4 - "Community 4"
Cohesion: 0.05
Nodes (44): Campaign, caseSla, CaseStatus, Deal, LOST_REASONS, QuoteLine, Status, STATUSES (+36 more)

### Community 5 - "Community 5"
Cohesion: 0.10
Nodes (41): ALLOWED_STARTS, ConflictType, DAY_SHORT, DAYS, detectConflicts(), DURATIONS, durToHeight(), FACULTY_COLOURS (+33 more)

### Community 6 - "Community 6"
Cohesion: 0.07
Nodes (38): AccentButton(), GhostButton(), toneText(), ScriptTab(), QueriesTab(), agoMin(), applyIncidents(), Beat (+30 more)

### Community 7 - "Community 7"
Cohesion: 0.07
Nodes (36): Arm, ARMS, AuditEntry, buildSubjects(), checkField(), CheckLevel, CRF_FIELDS, CrfTab() (+28 more)

### Community 8 - "Community 8"
Cohesion: 0.12
Nodes (30): Lead, LeadInbox(), when(), OwnerBar(), BarList(), browserOf(), delta(), DeltaChip() (+22 more)

### Community 9 - "Community 9"
Cohesion: 0.06
Nodes (33): AcctType, DEPARTMENTS, DocStamp, ErpData, GLEntry, GLLine, OrderLine, PayrollRun (+25 more)

### Community 10 - "Community 10"
Cohesion: 0.09
Nodes (30): Meter(), BACKUP_JOBS, BACKUP_STATUS, BackupJob, GaugeTile(), HealthTab(), INSTANCE, pctTone() (+22 more)

### Community 11 - "Community 11"
Cohesion: 0.08
Nodes (29): CARD_TXNS, CartLine, CASH_TXNS, CATEGORIES, DAY_REVENUE, DAY_TXNS, HOURLY_SALES, HOURS (+21 more)

### Community 12 - "Community 12"
Cohesion: 0.07
Nodes (29): Account, accountBalances(), accountTypes(), Asset, ASSET_NAMES, BomLine, Customer, CUSTOMER_GROUPS (+21 more)

### Community 13 - "Community 13"
Cohesion: 0.10
Nodes (27): AGENTS, Asset, ASSET_ICON, ASSET_TONE, ASSETS, AssetStatus, Category, fmtMin() (+19 more)

### Community 14 - "Community 14"
Cohesion: 0.14
Nodes (27): avatarFor(), bookPrice(), invoiceTotal(), money(), AddContactModal(), ApiCredit(), Avatar(), BlueprintModal() (+19 more)

### Community 15 - "Community 15"
Cohesion: 0.10
Nodes (25): CRM Demo (/crm), Deal Pipeline with Weighted Forecast, ERP Demo (/erp), Live Double-Entry General Ledger, Lead One-Click Conversion, CRM localStorage Persistence, Manufacturing (BOM + Routing), mulberry32 Seeded Data (DummyJSON/randomuser/DiceBear) (+17 more)

### Community 16 - "Community 16"
Cohesion: 0.18
Nodes (20): ProjectDetail(), Props, ProjectGallery(), Props, categories, categoryIcon, Projects(), useAuth() (+12 more)

### Community 17 - "Community 17"
Cohesion: 0.25
Nodes (24): cx(), StatusTag(), money(), opCostPerUnit(), orderTotal(), Accounting(), ApiCredit(), Assets() (+16 more)

### Community 18 - "Community 18"
Cohesion: 0.16
Nodes (14): lucide-react, coursework, focusAreas, profile, Reference, references, SkillGroup, skillGroups (+6 more)

### Community 19 - "Community 19"
Cohesion: 0.17
Nodes (15): @supabase/supabase-js, Contact(), ContactForm(), PAY_CURRENCIES, PaymentCard(), socialIcon, AuthContext, AuthValue (+7 more)

### Community 20 - "Community 20"
Cohesion: 0.19
Nodes (14): react, About(), Education(), Hero(), MobileCTA(), links, Navbar(), References() (+6 more)

### Community 21 - "Community 21"
Cohesion: 0.10
Nodes (19): compilerOptions, allowImportingTsExtensions, baseUrl, isolatedModules, jsx, lib, module, moduleDetection (+11 more)

### Community 22 - "Community 22"
Cohesion: 0.12
Nodes (15): compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module, moduleDetection, moduleResolution, noEmit (+7 more)

### Community 23 - "Community 23"
Cohesion: 0.15
Nodes (8): buildSystemPrompt(), ChatMessage, currentAge(), OpenResult, ProviderConfig, ProviderName, PROVIDERS, Role

### Community 24 - "Community 24"
Cohesion: 0.30
Nodes (11): ALLOWED_CURRENCIES, DEFAULT_CURRENCY, handleCreate(), handleVerify(), jsonResponse(), PAY_HOST, Payload, postXml() (+3 more)

### Community 25 - "Community 25"
Cohesion: 0.20
Nodes (11): AgeOrbit(), BIRTH_MS, Breakdown, compute(), Frames, HALO, Key, pad() (+3 more)

### Community 26 - "Community 26"
Cohesion: 0.27
Nodes (12): lineNet(), quoteGrand(), quoteSubtotal(), quoteTax(), Campaigns(), fmtDate(), LineTable(), Meter() (+4 more)

### Community 27 - "Community 27"
Cohesion: 0.22
Nodes (9): Body, callProvider(), FnContext, json(), Msg, ProviderConfig, ProviderName, PROVIDERS (+1 more)

### Community 28 - "Community 28"
Cohesion: 0.20
Nodes (9): react-router-dom, ChatWidget(), Dot(), GREETING, Msg, Provider, Role, credentials (+1 more)

### Community 29 - "Community 29"
Cohesion: 0.20
Nodes (7): BtnProps, Fact, TabDef, Tone, TONE_BAR, TONE_FILL, TONE_TEXT

### Community 30 - "Community 30"
Cohesion: 0.38
Nodes (10): Panel(), Section(), Stat(), BackupTab(), OverviewTab(), DashboardTab(), LatencyTab(), InventoryTab() (+2 more)

### Community 31 - "Community 31"
Cohesion: 0.22
Nodes (9): buildErpData(), fetchErpData(), fetchPeople(), fetchProducts(), logoFor(), mulberry32(), pick(), pickN() (+1 more)

### Community 32 - "Community 32"
Cohesion: 0.29
Nodes (3): FnContext, json(), readTotal()

### Community 33 - "Community 33"
Cohesion: 0.29
Nodes (8): CalendarView(), coachReply(), Dashboard(), fmtDay(), fmtTime(), inboundReaction(), InboxView(), suggestReplies()

### Community 34 - "Community 34"
Cohesion: 0.25
Nodes (7): checkQuestions, faqs, frameworks, PHOTO, principals, ReadinessCheck(), services

### Community 35 - "Community 35"
Cohesion: 0.33
Nodes (6): COMMANDS, darkTokens, Line, run(), TermLink(), education

### Community 36 - "Community 36"
Cohesion: 0.67
Nodes (3): avatarFor(), FALLBACK_PEOPLE, Avatar()

## Knowledge Gaps
- **17 isolated node(s):** `@types/react`, `@types/react-dom`, `autoprefixer`, `eslint`, `postcss` (+12 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 394 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `Community 20` to `Community 0`, `Community 1`, `Community 3`, `Community 4`, `Community 5`, `Community 6`, `Community 7`, `Community 8`, `Community 9`, `Community 10`, `Community 11`, `Community 13`, `Community 16`, `Community 18`, `Community 19`, `Community 25`, `Community 28`, `Community 29`, `Community 34`, `Community 35`?**
  _High betweenness centrality (0.180) - this node is a cross-community bridge._
- **What connects `@types/react`, `@types/react-dom`, `autoprefixer` to the rest of the system?**
  _17 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.06140350877192982 - nodes in this community are weakly interconnected._
- **Why does `lucide-react` connect `Community 18` to `Community 0`, `Community 1`, `Community 34`, `Community 3`, `Community 4`, `Community 5`, `Community 6`, `Community 7`, `Community 8`, `Community 9`, `Community 10`, `Community 11`, `Community 13`, `Community 16`, `Community 19`, `Community 20`, `Community 28`, `Community 29`?**
  _High betweenness centrality (0.146) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.06768905341089371 - nodes in this community are weakly interconnected._
- **Why does `cx()` connect `Community 17` to `Community 0`, `Community 4`, `Community 5`, `Community 6`, `Community 7`, `Community 9`, `Community 10`, `Community 11`, `Community 13`, `Community 14`, `Community 29`, `Community 30`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.034902168164992066 - nodes in this community are weakly interconnected._
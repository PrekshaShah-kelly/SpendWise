# Claude Code Prompt — SpendWise Flow v3.0 Interactive Prototype

> Paste everything below this line into Claude Code as a single prompt. It is written as a project brief plus implementation spec. Anything in square brackets `[…]` is a knob you can tune before sending.

---

## 1. Project Brief

Build a **fully interactive, click-through web prototype** of **SpendWise Flow v3.0**, a B2B spend-management SaaS platform (corporate card + software) used by mid-market and enterprise finance teams. The prototype must look and feel like a real production app — not a wireframe, not a slide deck. Think of the polish level of Ramp, Brex, Mercury, or Linear.

This is a **demo prototype**: no real backend, no real auth, no real payments. Use realistic **seeded mock data** held in memory (and persisted with `localStorage` so refresh doesn't wipe state). Every primary action must respond instantly with optimistic UI updates, toasts, and state changes — the user should never hit a dead button.

The prototype must support a **persona switcher** in the top bar (Devon, Luis, Anjali, Diane) so a single user can demo all four perspectives without logging out. Switching personas re-skins the navigation, dashboard widgets, alerts, and CTAs to match what that persona cares about.

---

## 2. Product Context (read carefully before coding)

**Company:** SpendWise Technologies
**Product:** SpendWise Flow — physical corporate charge card + software platform (expense tracking, policy enforcement, automated receipt matching, budget controls, financial analytics).
**Current version:** 2.5. **Building toward:** 3.0.
**Customer segment:** mid-market and enterprise finance teams (500–5,000 employees).

### 2.1 The Four Personas

| Persona | Role | Primary lens | Biggest pains | Top goals |
|---|---|---|---|---|
| **Devon Dambra**, 32, Denver | Mid-Level Software Engineer (card holder, not finance) | Mobile-first, low-touch, "just works" | Re-uploading the same receipt, unclear policy, alert spam, approval black hole, clunky mobile UX | Swipe-snap-done in under 30 sec, never get pinged twice, see approval status at a glance |
| **Luis Torres**, 39 | Procurement Manager (reports to VP Finance) | Proactive risk + vendor strategy | No view of vendor overlap/duplicates, manual policy review, ERP integration gaps, no real-time vendor utilization, blind to employee buying behavior | Cost savings via vendor consolidation, proactive issue spotting, automated approval routing, trusted-advisor reputation |
| **Anjali Patel**, 28, Chicago | FP&A Analyst (reports to Director of FP&A) | Trend analysis, month-end close | Data scattered across systems, late employee receipts blocking reports, ad-hoc exec asks, categorization errors, no anomaly flagging | Faster cleaner close, calm month-end, analytics-driven reputation, proactive insight surfacing |
| **Diane Chen**, 42 | Corporate Controller (reports to CFO, **the buyer**) | Close speed, audit risk, compliance | Delayed close cycles, no mid-cycle visibility, inconsistent policy enforcement, painful audit prep, transaction-volume overwhelm | Hit close deadlines, low audit risk, keep tooling under budget, improve team efficiency without more headcount |

Devon, Luis, Anjali are **users**. Diane is the **buyer** but also uses the product. Build all four experiences.

### 2.2 The 2026 Roadmap — Every Epic Must Be Represented

The prototype must surface **every one of these epics** somewhere in the UI — either as a working interactive feature or, where unavoidable, as a polished "coming this quarter" preview card with realistic mock detail. Mark each clearly with a status badge: **Live**, **Beta**, **Q2**, **Q3**, **Q4**.

**Theme — Audit-Readiness & Compliance**
1. **Audit Prep Mode** — one-click export of categorized transactions, auto-generated compliance reports by policy, role-specific prep checklist views. *(Diane)*
2. **Auto-Tagging Expenses** — rule-based tagging by vendor type and spend category, editable tags with version history, admin override workflows. *(Diane)*
3. **Self-Serve Audit Reports** — configurable report templates, scheduled delivery, PDF/CSV/JSON export. *(Diane, Q4 preview)*
4. **AI-Powered Compliance Integrations** — bi-directional sync with GRC tools, rule-matching by internal/regulatory policy, traceability logs. *(Diane)*

**Theme — Flexible Approval Workflow Engine**
5. **Customizable Approval Workflows** — UI builder for rule logic by threshold/department/vendor, exception routing, multi-stage approvals, real-time rule testing. *(Luis)*
6. **Approval Rules Expansion** — conditional logic by budget owner or cost center, multi-channel notifications (email/Slack/in-app), historical approval-timeline insights. *(Luis)*
7. **Custom Spend Rule Workflows** — visual workflow builder with conditions/actions, templates for travel/software/etc., audit log of changes. *(Luis)*

**Theme — Vendor Insights & Optimizations**
8. **Vendor Insights Dashboard** — vendor ranking by spend/frequency/compliance, price benchmarking across similar vendors, exportable filtered reports. *(Luis)*
9. **Vendor Discount Negotiation Engine** — spend-threshold alerts to qualify for bulk discount, generated outreach email drafts, industry benchmark comparison. *(Luis)*

**Theme — Smart Receipt Matching & Spend Assistant**
10. **Smart Receipt Matching Phase 1** — OCR receipt processing, match by timestamp/vendor/amount, confidence score + manual override. *(Devon)*
11. **GenAI-Powered Spend Assistant** — natural-language query interface, suggested optimization insights, chat history with Excel export. *(Diane primary, all personas can use)*

**Theme — Automated Reconciliation Enhancements**
12. **International Receipt Matching** — currency conversion by transaction date, multilingual OCR, region-specific compliance checks. *(Devon)*
13. **Auto Categorization Improvements** — reinforcement learning, real-time correction suggestions, bulk categorize for repeat merchants. *(Devon)*

**Theme — Proactive Alerts for Spend Anomalies**
14. **Spend Anomaly Detection / Expanded Models** — ensemble models, risk scoring with alert rules, exportable anomaly logs. *(Diane)*
15. **Smart Month-End Close Recommendations** — suggested journal entries/reconciliations, anomaly flagging for late entries or large variances, audit trail of accept/reject. *(Anjali)*
16. **Streamlined Alert Settings** — per-alert toggles, channel selection (email/Slack/in-app), role-based defaults with reset. *(Diane, fixes alert fatigue for everyone)*

**Theme — Launch Modular Platform & Public APIs**
17. **Modular API Platform (v1)** — expense submission/retrieval endpoints, API key + auth management, sample Postman collections. *(All personas)*
18. **Expand API Coverage** — vendor/user management endpoints, filtering + pagination, webhook subscriptions for approval/status events. *(All)*
19. **Full Modular API Release** — developer portal with interactive docs, Python/Java/JS SDKs, OAuth2 + sandbox keys. *(All, Q3 preview)*

**Theme — Expansion of Partner Integrations Ecosystem**
20. **Partner Integration Marketplace** — directory UI for certified apps, click-to-enable, ratings/usage/docs. *(All)*

**Theme — Dashboards & Adoption**
21. **Role-Based Analytics Dashboards** — dashboard presets per role (Controller/FP&A/Procurement), custom KPI selection + filtering, save/share with permissions. *(Diane, Luis, Anjali)*
22. **Insights Dashboard** — surfaced as Anjali's home view as well. *(Anjali)*

### 2.3 The Business Objectives (these are KPI tiles in dashboards)

- **Retain mid-market customers** → renewal-rate widget
- **Increase client savings per $ spent** → savings YTD tile (animate count-up)
- **Reduce time-to-close for finance teams** → days-to-close trend chart
- **Improve customer lifetime value** → LTV trend tile

---

## 3. Tech Stack

- **Framework:** Next.js 14 (App Router) + TypeScript, strict mode on
- **Styling:** Tailwind CSS + **shadcn/ui** (install components as needed: `button`, `card`, `dialog`, `sheet`, `tabs`, `command`, `dropdown-menu`, `select`, `input`, `textarea`, `switch`, `checkbox`, `badge`, `avatar`, `tooltip`, `toast` (sonner), `progress`, `skeleton`, `separator`, `table`, `popover`, `calendar`, `accordion`)
- **Icons:** `lucide-react`
- **Charts:** `recharts` for line, bar, area, donut; use the same color tokens as the design system
- **Animation:** `framer-motion` for page transitions, list reorders, modal entrances, count-ups
- **State:** Zustand for app-wide store (current persona, notifications, settings), React Query patterns simulated against a local mock layer
- **Persistence:** `localStorage` via a thin wrapper (`/lib/storage.ts`) so refresh keeps state. Provide a "Reset demo data" button in the top-bar settings menu.
- **Mock layer:** `/lib/mock/` exports typed factories. Add a 200–600ms artificial latency on "API" calls so loading states are visible.
- **Forms:** `react-hook-form` + `zod` for the workflow/rule builders
- **Routing:** Next.js App Router. Persona is stored in the Zustand store; routes are shared across personas but dashboards/nav re-render based on `currentPersona`.

---

## 4. Design System (use this exactly)

### 4.1 Brand
SpendWise's mark is a blue + green interlocking shape. Lean into a calm, trustworthy fintech palette — close to Mercury / Ramp, not flashy.

### 4.2 Color tokens (Tailwind config)

```
brand-blue-900   #0A2540   (primary text on light, deep accent)
brand-blue-600   #1E5EFF   (primary action, links)
brand-blue-50    #EEF3FF   (primary surface tint)
brand-green-500  #16C47A   (success, savings, positive delta)
brand-green-50   #E8FAF1
amber-500        #F59E0B   (warning, anomaly, attention)
red-500          #EF4444   (error, over-budget, rejected)
neutral-950      #0B0F19
neutral-900      #111827
neutral-700      #374151
neutral-500      #6B7280
neutral-200      #E5E7EB
neutral-100      #F3F4F6
neutral-50       #F9FAFB
```

Background is `neutral-50`. Cards are pure white with `border-neutral-200` and `shadow-sm`. Active/selected states use `brand-blue-50` background with `brand-blue-600` accent border-left.

### 4.3 Typography
- Font: **Inter** (via `next/font/google`), with `font-feature-settings: 'cv11', 'ss01'`.
- Display: `text-3xl font-semibold tracking-tight`
- H1: `text-2xl font-semibold`
- H2: `text-lg font-semibold`
- Body: `text-sm`
- Tabular numerals on every number (`tabular-nums`).

### 4.4 Layout
- Persistent left sidebar (240px, collapsible to 64px icon-rail)
- Top bar (56px): breadcrumbs left, search center, persona switcher + notifications + avatar right
- Page padding: `px-8 py-6` desktop; switch to single-column with bottom nav on mobile breakpoint (especially for Devon's flows)
- Max content width: `max-w-7xl mx-auto`
- Generous whitespace. Never cram. Cards have `p-6`.

### 4.5 Components — must-have patterns
- **KPI Tile:** label (xs uppercase neutral-500), value (3xl semibold), delta chip (sm, green/red with arrow), sparkline (recharts, 40px tall, no axes)
- **Status Badge:** pill, 10px text, semantic colors (Live=green, Beta=blue, Q2/Q3/Q4=neutral with calendar icon)
- **Empty state:** centered icon in tinted circle, title, one-line subtitle, primary action button
- **Loading state:** shadcn `Skeleton` matching the final layout's footprint — never spinners on full pages
- **Toast:** use sonner; success toasts auto-dismiss in 3s, errors require dismiss

### 4.6 Motion
- Page transitions: 200ms ease-out fade + 4px y-translate
- List items mount with `framer-motion`'s `AnimatePresence` + stagger 30ms
- Number changes animate (count-up) over 600ms
- Toasts slide in from top-right

---

## 5. Information Architecture

### 5.1 Top-level routes (shared across personas; nav items shown depend on persona)

```
/                         → role-based dashboard (different widgets per persona)
/expenses                 → expense feed + detail drawer
/expenses/new             → quick-submit (mobile-optimized) — Devon's primary path
/approvals                → approval inbox
/workflows                → approval workflow builder (Luis)
/workflows/new            → visual builder
/vendors                  → vendor insights dashboard (Luis)
/vendors/[id]             → vendor detail + benchmark
/vendors/negotiation      → discount negotiation engine
/analytics                → role-based analytics dashboards
/analytics/dashboards/new → dashboard preset builder
/close                    → month-end close hub (Anjali primary, Diane visible)
/audit                    → audit prep mode (Diane)
/audit/reports            → self-serve audit reports
/anomalies                → spend anomaly detection feed
/assistant                → GenAI Spend Assistant (chat)
/integrations             → partner marketplace
/developers               → API platform + docs
/settings                 → alerts, policy, team, account
/settings/alerts          → streamlined alert settings
```

### 5.2 Sidebar nav per persona

**Devon (Engineer):** Home, New expense (FAB-style primary), My expenses, Receipts inbox, Notifications, Help
**Luis (Procurement):** Home, Approvals, Workflows, Vendors, Negotiation, Anomalies, Analytics
**Anjali (FP&A):** Home, Month-end close, Analytics, Anomalies, Assistant, Expenses
**Diane (Controller):** Home, Audit, Approvals, Anomalies, Compliance, Analytics, Assistant, Settings

The **persona switcher** lives in the top bar with avatars + names; switching is instant, no reload, smooth crossfade.

---

## 6. Detailed Screen Specs

> For each, the prototype must render the screen *and* let the user complete at least one happy-path interaction. Build seeded data so screens look populated, not empty.

### 6.1 Persona Switcher / Welcome (`/`)
First-visit modal: "Choose a persona to demo." Cards for each of the four with avatar, role, one-line value-prop, and a "Continue as [name]" button. Persist choice. Always switchable from the top bar.

### 6.2 Devon — Home & Quick Submit

**Home (`/` while persona=Devon):**
- Greeting: "Good morning, Devon"
- Single bold KPI tile: "**3** expenses need your action" with one-click resolution
- Below it: **Approval status timeline** of his last 5 submissions, each as a horizontal stepper (Submitted → Matched → Reviewed → Approved/Rejected) — *solves "approval black hole"*
- Floating action button bottom-right: "**+ New expense**"
- Below: smart card "Receipts waiting to match (2)" → tap to bulk-match in one screen — *solves duplicate uploads*

**New expense (`/expenses/new`) — mobile-optimized full-screen flow:**
1. Big amount input with currency selector (USD default, foreign currencies trigger "International receipt matching" badge with auto FX-rate stamp)
2. Category — auto-suggested with confidence % (Auto-Tagging Expenses live). Confidence ≥85% → green check; <85% → shows "Review suggestion" with top 3 alternatives
3. Receipt — "Take photo" button. Click it: show a polished simulated camera capture (animated scan line + extraction overlay pulling vendor, amount, date, tax). Animate "Match found ✓ — auto-attached to your last Lyft charge" — *Smart Receipt Matching Phase 1*
4. Policy check — inline green banner: "✓ Within travel policy ($50 meal limit)" OR amber: "⚠ Above $75 entertainment cap — needs manager note." Tap the policy line to expand and read the exact rule — *fixes "doesn't always know what's in/out of policy"*
5. Memo (optional)
6. Sticky submit bar at bottom: "Submit & next" / "Submit & done"

After submit: toast "Sent to Maya for approval — usually responds in 4h", expense appears at top of /expenses feed, status badge **Pending review**, approval timeline now shows step 2.

### 6.3 Luis — Procurement Hub

**Home:**
- Four KPI tiles: Open approvals (with count badge), Spend under management this quarter ($1.42M), Vendor consolidation savings YTD ($186K, animate +$12K on first view), Policy violations flagged this week (7)
- **Approvals queue widget:** top 5 pending, each with amount, requester avatar, vendor, AI risk score, one-click approve/reject. Inline reject must show pre-written reason chips ("Out of policy", "Try preferred vendor", "Need quote") — *removes manual review tedium*
- **Vendors to consolidate** alert card: "Detected 3 duplicate vendors for cloud storage — potential savings $14K/yr." Click → Vendor Insights with filter pre-applied.
- "Discount eligible" card: "AWS spend hit $250K threshold — eligible for 8% bulk discount. Draft email?" → opens Negotiation Engine pre-filled.

**Workflows (`/workflows`) — list of rules with status, trigger summary, last fired, edit/duplicate/disable.**

**Workflow Builder (`/workflows/new`):**
A two-pane visual builder. Left: canvas with draggable nodes (TRIGGER → CONDITIONS → ACTIONS). Right: properties panel for the selected node.
- Trigger types: New expense, New vendor, Threshold hit, Policy violation
- Condition operators: amount >/</=, department=, vendor in list, cost-center=, requester role=
- Actions: Require manager approval, Route to finance, Auto-approve, Notify Slack channel, Block submission
- "Test rule" tab: paste a sample expense and see which branch fires (real-time validation)
- Templates dropdown: Travel >$500, Software renewal, New vendor onboarding, International transaction
- Save: animates rule into the rules list with a green "Live" badge.

**Vendor Insights (`/vendors`):**
- Sortable table: Vendor, Category, Spend YTD, # transactions, Avg invoice, Compliance score (0–100), Benchmark vs peer cos. ("12% above median"), Action menu
- Top: filter chips (Top 20 by spend, At-risk, Eligible for discount, Duplicates suspected)
- Click a row → drawer with: spend timeline chart, top buyers in your company, contract end date countdown, "Negotiate now" button.

**Negotiation Engine (`/vendors/negotiation`):**
List of eligible negotiations. Each card: vendor, current spend, benchmark gap ("Peers pay 11% less"), suggested play. Click "Draft email" → modal with editable, well-written outreach copy citing concrete numbers. Buttons: Copy, Send via Gmail (simulated), Schedule reminder.

### 6.4 Anjali — FP&A Hub

**Home (Insights Dashboard):**
- Hero strip: 4 tiles — Days to close (5.2, down 1.1), Categorization accuracy (94%, up 2pp), Late receipts (12), Anomalies flagged (3)
- **Smart Month-End Close panel:** Numbered checklist of suggested journal entries with one-click "Post" or "Skip". Each item shows confidence + reasoning ("3 standard rent allocations detected — same as last 6 months"). Posting one animates strike-through + advances the close-progress bar at the top.
- **Trends:** stacked area chart of spend by category, 12-month rolling. Tooltip on hover.
- **Anomaly carousel:** 3 anomaly cards with "Investigate" CTA → opens detail drawer with the transaction, similar-past-transactions, and the model's reason ("Vendor never invoiced on weekends before").
- **"Ask the assistant" prompt suggestion chips** at the bottom: "Why did marketing spend spike in March?", "Which departments are over budget?", "Top 10 vendors this quarter" → opens `/assistant` pre-seeded.

**Analytics (`/analytics`):**
Persona-aware dashboard presets. Tabs: Controller view / FP&A view / Procurement view (user can switch and save custom). Drag-to-rearrange tiles. "Save as preset" + share modal with permission controls (View/Edit/Owner).

### 6.5 Diane — Controller & Buyer

**Home — Executive Dashboard:**
- Top hero: large "**Days to close: 5.2**" with trend sparkline and "Target: 4.0" pace badge
- Side hero: "**Audit readiness score: 88/100**" donut with "12 items to address" link
- KPI row: Open exceptions, Policy compliance %, Auto-categorized %, GRC sync status
- **AI-powered compliance integrations widget:** sync status with named GRC tools (Vanta, AuditBoard, Drata), last sync time, rule-match summary
- Risk-scored anomaly feed: top 5 anomalies with severity, value, and "Acknowledge / Investigate / Dismiss" actions
- "Ask the assistant" embedded chat strip at bottom

**Audit Prep Mode (`/audit`):**
- Top: "Prepare for: [Q4 2025 SOX audit ▾]" selector with date range
- Role-specific checklist (Controller view): "Export Q4 transactions", "Confirm policy versions", "Reconcile vendor list", "Sign-off journal entries" — each with progress, owner avatar, due date, one-click action
- "Generate audit pack" big button → modal with toggles for what to include → animated progress → toast "Audit pack ready (847 pages, 14 reports)" + downloadable mock PDF + CSV
- Tab "Reports" → Self-Serve Audit Reports list, template gallery, scheduled deliveries

**Spend Anomaly Detection (`/anomalies`):**
Feed view with risk-score bars, model name, confidence, action menu. Click → drawer with full reasoning and "Add to alert rule" CTA.

**Settings → Alerts (`/settings/alerts`) — the alert-fatigue fix:**
- Section per alert category (Approvals, Anomalies, Vendor, Policy, System)
- Each row: alert name, description, channel toggles (Email / Slack / In-app), severity slider (Info / Warning / Critical), frequency (Realtime / Daily digest / Weekly)
- "Reset to role defaults" link
- "Quiet hours" block: time-range picker, days-of-week selector
- *This screen solves the "overwhelmed by alerts" feedback for everyone, not just Diane.*

### 6.6 Cross-cutting — GenAI Spend Assistant (`/assistant`)

ChatGPT-style chat UI scoped to spend data.
- Left rail: chat history (with "Pinned", "Today", "Earlier this week" groups), "New chat" button
- Center: messages with markdown rendering. Assistant replies are streamed (simulated character-by-character at 30ms/char). Replies often include an embedded chart (recharts) and a "Export to Excel" button on tables
- Right rail (optional, toggle): "Sources" — which datasets / transactions the answer drew from
- Suggested prompts above the input vary by persona
- Top bar of chat shows "Powered by SpendWise GenAI · Your data stays in your tenant"

Seed 4–5 realistic Q&A pairs per persona so demos always show something good.

### 6.7 Cross-cutting — Partner Integration Marketplace (`/integrations`)

- Hero: search + category filters (ERP, GRC, HRIS, Productivity, BI)
- Card grid: each integration has logo, name, description, install count, rating, "Connect" button. Use realistic names: NetSuite, QuickBooks, Sage Intacct, Workday, Vanta, Drata, AuditBoard, Slack, Microsoft Teams, Tableau, Looker, Snowflake, Google Workspace
- Connected ones get a green check badge + "Manage"
- Detail page (modal): tabs Overview / Permissions / Setup / Reviews

### 6.8 Cross-cutting — Developer Portal (`/developers`)

- Tabs: Overview / API Reference / SDKs / Webhooks / Keys
- Overview: hero with code sample (syntax-highlighted, copy button), feature list, "Quickstart" CTA
- API Reference: left nav of endpoints (Expenses, Vendors, Users, Approvals), main pane with method, path, params, response schema, "Try it" button that runs a mock request and shows JSON response
- SDKs: cards for Python / JS / Java with `npm install` / `pip install` snippets
- Webhooks: event subscriptions list, "Add subscription" form
- Keys: list with masked keys, last used, scopes, "Generate new key" — show key once in a modal with copy button + warning

### 6.9 Cross-cutting — Notifications Center

Top-bar bell icon → dropdown with grouped notifications (Today / Yesterday / Earlier). Each has icon, title, snippet, time, action button. "Mark all read" + "Notification settings" links.

### 6.10 Cross-cutting — Command palette (Cmd-K)

shadcn `Command` component. Searches: pages, expenses, vendors, people, settings. Recent searches at top. Persona-aware suggestions.

---

## 7. Mock Data Spec

Create `/lib/mock/seed.ts` with deterministic seeded data:

- **Users:** 25 employees across Engineering, Marketing, Sales, Operations, Finance — names, avatars (use `https://i.pravatar.cc/100?u=[id]`), role, department
- **Vendors:** 40 vendors across categories (Travel, Software, Cloud, Office, Marketing, Legal, Consulting) with spend history
- **Expenses:** 300 expenses spanning the last 90 days, varied amounts, statuses (Pending, Approved, Rejected, Reimbursed), categories, with 15–20 having receipt-match issues for Devon's flows
- **Approval rules:** 8 pre-built rules of varying complexity
- **Anomalies:** 12 anomalies with risk scores, model names, transaction refs
- **Notifications:** 20 notifications across the 4 personas
- **GenAI chat history:** 4–5 seeded conversations per persona with multi-turn realistic content

All amounts realistic for a 500-person SaaS company.

---

## 8. Interactions & Acceptance Criteria

The prototype passes review when **every one of the following demo paths works end-to-end without console errors**:

1. **Devon — Submit and track an expense:** swap to Devon → tap `+ New expense` → simulate camera capture → policy banner appears → submit → see toast → land on `/expenses` showing it at top with timeline step 1 of 4 lit.
2. **Devon — Resolve a duplicate receipt:** from home, tap "Receipts waiting to match (2)" → match both in a single screen → toast → counter decrements.
3. **Luis — Build a custom approval workflow:** navigate to `/workflows/new` → drag trigger + 2 conditions + action onto the canvas → test with sample → save → see it appear "Live" in rules list.
4. **Luis — Drive vendor consolidation:** click home alert "3 duplicate vendors detected" → land on `/vendors` with filter applied → open drawer → click "Negotiate now" → email draft modal appears with realistic copy → copy/send.
5. **Anjali — Run smart month-end close:** open Home → click "Post" on 3 suggested journal entries → progress bar advances → "Days to close" tile animates downward.
6. **Anjali — Ask the assistant:** click a suggested chip → land in `/assistant` with prompt pre-seeded → answer streams in with an embedded chart → "Export to Excel" downloads a mock `.csv`.
7. **Diane — Generate an audit pack:** `/audit` → select date range → click "Generate audit pack" → animated progress → toast → mock PDF appears in a downloads tray.
8. **Diane — Tame alert fatigue:** `/settings/alerts` → switch 4 alerts to "Daily digest" → toggle Slack off for two categories → enable quiet hours weekends → save → toast.
9. **Any persona — Use the GenAI Spend Assistant** with multi-turn back-and-forth and at least one chart in a reply.
10. **Any persona — Browse the Partner Marketplace** and "Connect" Vanta → it moves to Connected state and appears as synced in Diane's home compliance widget.
11. **Any persona — Open the developer portal**, copy a code sample, and click "Try it" on an endpoint to see a mock JSON response.
12. **Persona switcher** transitions smoothly between all four with the sidebar, dashboard widgets, and notifications re-rendering correctly.
13. **Refresh the page** — all state survives (current persona, completed close tasks, alert prefs, connected integrations, posted journal entries).
14. **Reset demo** button clears localStorage and re-seeds the data with a confirmation modal.

---

## 9. Quality bar (do not skip)

- Every interactive element has a visible focus state (use `focus-visible:ring-2 ring-brand-blue-600 ring-offset-2`)
- Keyboard-navigable from end to end: tab order makes sense, Esc closes dialogs, Cmd-K opens command palette
- All text is **specific** — no Lorem Ipsum, no `Lorem` anywhere. Use realistic vendor names (AWS, Notion, Lyft, WeWork, DoorDash for Business, Adobe, Atlassian, GitHub, Snowflake, Figma, Zoom, Slack, LinkedIn Recruiter, etc.) and realistic dollar amounts.
- Empty states are designed, not blank.
- Mobile breakpoint (`md:` and below) actually works for Devon's flows — test at 375px width
- Dark-mode is **not required**; ship light mode only with clean polish
- README at the repo root with: how to run, design rationale, persona coverage matrix, epic coverage matrix (which epic lives at which route)

---

## 10. Persona × Epic Coverage Matrix (paste into the README)

Every cell below must be true in the final build:

| Epic | Where it lives | Personas served |
|---|---|---|
| Audit Prep Mode | `/audit` | Diane |
| Auto-Tagging Expenses | `/expenses/new`, `/expenses` | Devon, Diane |
| Customizable Approval Workflows | `/workflows`, `/workflows/new` | Luis, Diane |
| Modular API Platform (v1) | `/developers` | All |
| Vendor Insights Dashboard | `/vendors`, `/vendors/[id]` | Luis, Diane |
| Smart Receipt Matching Phase 1 | `/expenses/new` (capture flow) | Devon |
| Approval Rules Expansion | `/workflows`, notifications | Luis, Diane |
| Expand API Coverage | `/developers` | All |
| GenAI Spend Assistant | `/assistant` | All (Diane primary) |
| Streamlined Alert Settings | `/settings/alerts` | All (fixes alert fatigue) |
| Custom Spend Rule Workflows | `/workflows/new` templates | Luis |
| Role-Based Analytics Dashboards | `/analytics` | Diane, Luis, Anjali |
| Smart Month-End Close | `/close`, Anjali home | Anjali |
| Vendor Discount Negotiation Engine | `/vendors/negotiation` | Luis |
| Full Modular API Release | `/developers` (Q3 preview) | All |
| International Receipt Matching | `/expenses/new` (currency badge) | Devon |
| Auto Categorization Improvements | `/expenses/new` confidence + bulk | Devon, Anjali |
| Spend Anomaly Detection | `/anomalies`, Diane home | Diane, Anjali |
| AI-Powered Compliance Integrations | Diane home widget, `/integrations` | Diane |
| Partner Integration Marketplace | `/integrations` | All |
| Self-Serve Audit Reports | `/audit/reports` (Q4 preview) | Diane |
| Insights Dashboard | Anjali home, `/analytics` | Anjali |

---

## 11. Persona × Pain-Point Coverage Matrix (paste into the README)

| Persona | Pain | Solved by |
|---|---|---|
| Devon | Re-uploading the same receipt | Smart Receipt Matching auto-attaches; "Receipts waiting to match" bulk screen |
| Devon | Unclear if a purchase is in/out of policy | Inline policy banner on `/expenses/new` with tap-to-expand rule |
| Devon | Approval black hole | Per-expense approval timeline stepper on home + detail drawer |
| Devon | Mobile UX clunky | Dedicated mobile-first `/expenses/new` flow tested at 375px |
| Devon | Irrelevant alerts | Streamlined Alert Settings + role-default off for non-engineer alerts |
| Luis | Contract overlap / duplicate vendors | "Vendors to consolidate" home alert + Vendor Insights duplicate filter |
| Luis | Manual policy review | Workflow Builder with policy rules + auto-routing |
| Luis | No real-time vendor utilization | Vendor detail drawer with live spend chart + benchmark |
| Luis | ERP integration gaps | Partner Marketplace shows NetSuite/Sage connected with last-sync time |
| Luis | Blind to employee buying behavior | Vendor detail "Top buyers in your company" panel |
| Anjali | Data scattered across systems | Insights Dashboard unifies; Assistant queries across data |
| Anjali | Late employee receipts blocking close | Late-receipts KPI tile + nudge button on home |
| Anjali | Ad-hoc exec questions | GenAI Spend Assistant with seeded answers + Excel export |
| Anjali | Categorization errors | Auto-Categorization with confidence + bulk fix |
| Anjali | No anomaly flagging | Anomaly carousel on home + `/anomalies` |
| Diane | Delayed close cycles | Days-to-close hero + Smart Month-End Close + Audit Prep |
| Diane | No mid-cycle visibility | Real-time dashboard with KPI hero + Insights |
| Diane | Inconsistent policy compliance | Workflow Engine + Compliance Integrations widget |
| Diane | Painful audit prep | Audit Prep Mode one-click pack generation |
| Diane | Transaction-volume overwhelm | Spend Anomaly Detection risk-scored feed |
| Diane | "Wary of AI" objection | Assistant tagline "Your data stays in your tenant" + traceability logs surfaced |

---

## 12. Final build instructions for Claude Code

1. Scaffold the Next.js + TypeScript + Tailwind + shadcn project, install all dependencies listed in §3, set up the design tokens in `tailwind.config.ts`, and create a clean folder structure: `/app`, `/components/ui` (shadcn), `/components/[domain]`, `/lib/mock`, `/lib/store`, `/lib/storage`, `/types`.
2. Build the persona store, persona switcher, top bar, and sidebar **first** — these touch every screen.
3. Build the mock data layer with a deterministic seeder and the `localStorage` persistence wrapper.
4. Build screens in this order: Devon home → Devon `/expenses/new` → Luis home → Workflow Builder → Vendor Insights → Anjali home → Month-End Close → Assistant → Diane home → Audit Prep → Alert Settings → Marketplace → Developer Portal → Anomalies → Analytics presets.
5. After each screen, verify against the acceptance criteria in §8. Do not move on until the demo path for that screen works.
6. Add framer-motion polish in a final pass — count-ups, list animations, page transitions.
7. Write the README with both coverage matrices, run instructions, and a "demo script" listing the 14 acceptance paths so anyone can demo the prototype in 10 minutes.

**When in doubt, prioritize feeling like a real shipping product over feature breadth.** Polish on the paths that demo Devon's mobile flow, Luis's workflow builder, Anjali's close hub, and Diane's audit pack — these four moments sell the prototype.

Begin.

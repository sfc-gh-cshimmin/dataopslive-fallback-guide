# Plan: Interactive Fallback Guide (Static HTML)

## Context

The reference file (`dataops_first_checks_decision_tree (1).html`) is a 824-line self-contained static HTML visual pack. It establishes the design system we will extend:

- **CSS variable tokens**: `--artifact-accent-info` (blue/decision), `--artifact-accent-success` (green/action), `--artifact-accent-warn` (yellow/warning), `--artifact-accent-pivot` (pink/pivot), `--artifact-accent-neutral` (tan/neutral)
- **Typography**: Inter, system-ui stack; card radius `22px`; eyebrow/badge pattern; `.kicker` label
- **Layout**: `.panel`, `.node`, `.matrix-card` patterns already defined
- **Dark mode**: `html[data-theme='dark']` override block already in place
- **No external dependencies**: zero CDN imports, pure HTML/CSS/JS

The working directory is empty. This is a net-new single file.

---

## Architecture

```mermaid
flowchart LR
    subgraph html [index.html]
        CSS[CSS Variables + Layout]
        DATA[rulesData + templatesData]
        ENGINE[Rule Evaluator JS]
        STATE[App State Object]
        VIEWS[View Renderer]
    end

    subgraph views [Views]
        V1[Triage Wizard]
        V2[Recommendation]
        V3[Incident Log]
    end

    subgraph storage [localStorage]
        LOG[incidentLog array]
    end

    DATA --> ENGINE
    STATE --> VIEWS
    V1 -->|answers| ENGINE
    ENGINE -->|match| STATE
    STATE --> V2
    V2 -->|auto-save| LOG
    LOG --> V3
```

### App state machine

```mermaid
stateDiagram-v2
    [*] --> intake
    intake --> evaluating : Submit (6 answers)
    evaluating --> recommendation : rule matched
    evaluating --> fallback : no match
    recommendation --> intake : Start over
    recommendation --> log : View Log
    fallback --> escalation_card
    log --> intake : New triage
```

---

## Implementation Steps

### Step 1 — Scaffold app shell with 3 views

**File: `index.html`**

Reuse the full CSS block from the reference file verbatim (tokens, dark mode, `.node`, `.panel`, `.badge`, `.kicker`). Add:

- Top nav with 3 tabs: **Triage** / **Recommendation** / **Log**
- `<main id="app-root">` as the render target
- `appState = { view: 'triage', answers: {}, result: null }` as the global state object
- `renderView()` function that switches content based on `appState.view`

New CSS additions needed:
```css
.wizard-step { display: grid; gap: 14px; max-width: 680px; margin: 0 auto; }
.wizard-question { font-size: 20px; font-weight: 700; }
.option-grid { display: grid; gap: 10px; }
.option-btn { ... /* large touch-friendly buttons */ }
.pivot-banner { background: var(--artifact-accent-pivot); border-radius: 18px; padding: 18px 20px; }
.copy-btn { ... }
```

---

### Step 2 — Rules and templates data

All content is declared as JS `const` at the top of the `<script>` block.

**Rule record shape:**
```js
{
  rule_id: 'wrong_link',
  title: 'Wrong or unverified event link',
  confidence_base: 'high',
  stage: ['claim', 'auth'],         // matches issue_stage answers
  scope: ['single', 'group', 'all'], // matches affected_count bucket
  triggers: {
    error_keywords: ['404', 'not found', 'wrong event'],
    registered_first_required: false,
    incognito_helps: false,
  },
  score_weights: { scope_all: +2, stage_claim: +1, error_keyword_match: +3 },
  causes: ['Attendee is using a test link, bookmark, or old URL'],
  actions: [
    'Re-paste the exact production event link into chat right now',
    'Explicitly call out if a test event also exists in the room',
    'Have them close the old tab and open only the new link',
  ],
  pivot_threshold: null,
  learner_template_id: 'wrong_link_learner',
  room_template_id: 'wrong_link_room',
  support_template_id: null,
  pivot_template_id: null,
}
```

**8 MVP rules to seed:**

| rule_id | Key trigger signal |
|---|---|
| `wrong_link` | claim/auth stage + "not found" / many affected + link unverified |
| `registration_missing` | auth/sign-in stage + registered_first = no |
| `pool_capacity` | error contains "no accounts available" OR scope=all + claim stage |
| `stale_browser` | incognito not tried + scope=single + link/reg confirmed OK |
| `broken_instructions` | instructions_loading = no |
| `lab_env_issue` | stage = lab (post-login) |
| `backup_pivot` | scope=all + pivot already recommended by another rule |
| `demo_pivot` | scope=all + fix not obvious + class cannot wait |

**Template record shape:**
```js
{
  template_id: 'pool_capacity_room',
  type: 'room',         // learner | room | support | backup | demo
  title: 'Room-wide capacity delay',
  body: `Hi everyone — we have a short delay while additional accounts
finish preparing. Please stay on this page and try claiming again in 2–3 minutes.
We will keep you updated. Event link: {{event_link}}`,
  variables: ['event_link'],
}
```

**6 MVP templates to seed:** wrong_link_learner, wrong_link_room, pool_capacity_room, support_escalation, backup_event_pivot, demo_mode_pivot.

---

### Step 3 — Triage wizard (intake form)

6 questions rendered one at a time with a progress bar (step X of 6). Each step re-renders `#app-root`.

**Question sequence:**

```
Q1: How many attendees are blocked?
    [ Just one ] [ A few (2–5) ] [ Many / most of the room ]

Q2: Where in the flow are they stuck?
    [ Claim page ] [ Sign-in / auth ] [ Inside the lab ] [ Instructions button ] [ Other ]

Q3: What is the error or symptom? (free text, no required)
    <textarea placeholder="Paste the exact error text if available">

Q4: Did the attendee complete Registration before trying Sign-in?
    [ Yes ] [ No ] [ Not sure ]

Q5: Have you tried incognito mode or Reset state?
    [ Yes — it helped ] [ Yes — still broken ] [ Not yet ]

Q6: Are the lab instructions loading correctly?
    [ Yes ] [ No — broken / placeholder ] [ N/A ]
```

The answers object fed to the rule evaluator:
```js
{
  affected_count: 'single' | 'group' | 'all',
  issue_stage: 'claim' | 'auth' | 'lab' | 'instructions' | 'other',
  error_text: string,
  registered_first: 'yes' | 'no' | 'unsure',
  incognito_result: 'helped' | 'still_broken' | 'not_tried',
  instructions_loading: 'yes' | 'no' | 'na',
}
```

---

### Step 4 — Deterministic rule evaluator

```js
function evaluateRules(answers) {
  const scored = rulesData.map(rule => ({
    rule,
    score: scoreRule(rule, answers),
  }));
  scored.sort((a, b) => b.score - a.score);
  const best = scored[0];
  if (best.score <= 0) return { match: null, fallback: true };
  return {
    match: best.rule,
    confidence: best.score >= 5 ? 'high' : best.score >= 3 ? 'medium' : 'low',
    pivot_recommended: shouldPivot(answers, best.rule),
  };
}

function scoreRule(rule, answers) {
  let score = 0;
  if (rule.stage.includes(answers.issue_stage)) score += 2;
  if (rule.scope.includes(answers.affected_count)) score += 1;
  if (rule.triggers.registered_first_required && answers.registered_first === 'no') score += 3;
  if (rule.triggers.error_keywords?.some(k => answers.error_text?.toLowerCase().includes(k))) score += 3;
  if (rule.triggers.incognito_helps === false && answers.incognito_result === 'not_tried') score += 1;
  // ... etc per rule
  return score;
}

function shouldPivot(answers, rule) {
  return answers.affected_count === 'all'
    || (answers.incognito_result === 'still_broken' && answers.affected_count !== 'single')
    || rule.rule_id === 'backup_pivot'
    || rule.rule_id === 'demo_pivot';
}
```

**Fallback behavior:** if no rule scores > 0, render an escalation card with generic "collect email + error text + post to support channel" instructions.

---

### Step 5 — Recommendation view

Reuse `.node`, `.matrix-card`, `.badge` styles from reference file. Layout:

```
┌─────────────────────────────────────────────────────┐
│  [PIVOT BANNER — pink, full-width, if pivot=true]   │
│  "Stop troubleshooting. Move the room forward."     │
└─────────────────────────────────────────────────────┘

┌─────────────────────┐  ┌──────────────────────────┐
│  DIAGNOSIS          │  │  LIKELY CAUSES           │
│  [title]            │  │  • cause 1               │
│  Confidence: HIGH   │  │  • cause 2               │
└─────────────────────┘  └──────────────────────────┘

NEXT ACTIONS
  1. [action text]
  2. [action text]
  3. [action text]

[Templates section →]   [Start over]   [Save & View Log]
```

---

### Step 6 — Template panel with copy action

Below the recommendation, render linked templates as `.panel` cards. Variable substitution:

```js
function renderTemplate(tmpl, context) {
  let body = tmpl.body;
  for (const [k, v] of Object.entries(context)) {
    body = body.replaceAll(`{{${k}}}`, v || `[${k}]`);
  }
  return body;
}
```

Context is built from wizard answer fields (event_link if provided, attendee_name, etc.). Unfilled variables render as `[event_link]` placeholder so the instructor sees what to fill.

Each template card has a **Copy** button using `navigator.clipboard.writeText()`.

---

### Step 7 — localStorage incident log

On recommendation view load, auto-call `saveIncident()`:

```js
function saveIncident(answers, result) {
  const log = JSON.parse(localStorage.getItem('incidentLog') || '[]');
  log.unshift({
    id: Date.now(),
    timestamp: new Date().toISOString(),
    diagnosis_code: result.match?.rule_id || 'unmatched',
    title: result.match?.title || 'Unmatched',
    confidence: result.confidence || 'none',
    pivoted: result.pivot_recommended,
    affected_count: answers.affected_count,
    error_text: answers.error_text,
    outcome: null,   // filled on session close
    notes: '',
  });
  if (log.length > 100) log.pop();
  localStorage.setItem('incidentLog', JSON.stringify(log));
}
```

**Log view:** table or card list of recent incidents. Each row shows timestamp, diagnosis title, confidence, pivot flag. Clicking a row expands it and reveals an outcome selector (resolved / escalated / workaround / demo_mode / unresolved) and a notes textarea, both written back to localStorage on change.

---

### Step 8 — UX polish

- Progress bar on wizard: `Step 2 of 6` with a CSS width-based progress fill
- Keyboard navigation: `Enter` submits the current wizard step when a choice is selected
- Pivot banner is always the first thing rendered on recommendation view when applicable — not buried
- Mobile: existing `@media (max-width: 720px)` rules from reference file handle layout stacking
- "Back" button on wizard steps so instructor can correct an answer
- Dark mode toggle button (extend existing `html[data-theme='dark']` block with a toggle script)

---

## Critical Files

- `index.html` — the entire app; all CSS, JS, content, and structure in one self-contained file

---

## Verification

1. Open `index.html` directly in a browser (no server needed)
2. Walk through each of the 8 issue scenarios end-to-end and confirm the correct rule fires
3. Verify pivot banner appears for `affected_count=all` scenarios
4. Verify copy button writes template text to clipboard
5. Complete 2–3 triage sessions and check localStorage `incidentLog` persists across page reload
6. Test on mobile viewport (320px) and confirm no horizontal overflow

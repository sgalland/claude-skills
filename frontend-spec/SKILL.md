---
name: frontend-spec
description: Read a front-end codebase and produce a self-contained implementation specification a developer can hand to an AI coding assistant to plan and build the app. Enumerates every API call, inlines all detail (no external doc references), includes diagrams, and runs three verification passes before finalizing. Use when the user asks for a "front-end spec", "handoff spec", "rebuild spec", or wants a spec another team/AI could implement from.
---

# frontend-spec

Reads the current codebase and emits ONE self-contained Markdown specification. The output must be complete enough that a developer working with an AI coding assistant can plan and build the application without opening any other file in the source repo.

## Ground rules

These are non-negotiable — every step below enforces one of them.

1. **Self-contained.** No "see also", no "refer to X", no links to internal docs. If a detail lives in another file, inline it. External standards (RFCs, WCAG, ECMAScript) may be *named* but their relevant behavior must still be summarized in-line.
2. **Every API enumerated.** Method, path, request body shape, response shape, and every call site. Missing one is a failure of this skill.
3. **Stack = suggestion, not requirement.** Present the current stack as "known-good starting point"; explicitly note the implementing team chooses the actual stack.
4. **Diagrams required.** Mermaid preferred, ASCII acceptable. At minimum: authentication flow, routing, one flow per primary user role, any non-trivial state machine.
5. **Buildable-from.** Every route, guard, page (fields, copy, empty state, error state), state slice, storage key, env var, security requirement, and PWA requirement is specified.

## Steps

Track progress with TaskCreate so the user can see where you are. Steps 1–5 write the spec; steps 6–8 verify and finalize.

### 1. Confirm output location

Ask the user where to write the spec. Do not assume `docs/` exists.

If the answer is a directory, write to `<dir>/frontend-spec-<YYYY-MM-DD>.md` using the date from the `# currentDate` block in the context (or ask if not present).
If the answer is a full path, use it verbatim.
If the answer is "inline", skip the file and emit the final spec into the conversation.

### 2. Survey the codebase

Do not skim. Use Grep/Glob/Read (spawn `Explore` or `general-purpose` agents in parallel for broad codebases) to catalog:

- **Entry points** — index.html, root component, bootstrap file, service-worker registration.
- **Routing config** — every route, its path, its component, its guard(s), its lazy-loading behavior.
- **State management** — store shape, action types, reducers/effects/thunks, selectors, middleware, persistence.
- **API surface** — every network call. Look for `fetch(`, `axios`, `XMLHttpRequest`, generated SDK clients, GraphQL documents, WebSocket connections, EventSource, Server-Sent Events. Include the request-engine/interceptor layer if one exists.
- **Auth** — provider (Auth0, Cognito, custom), token storage, refresh flow, logout flow, role/permission model.
- **Pages** — for each routed page: the fields it displays, the copy (labels/messages) it renders, empty-state UI, error-state UI, loading UI, form validation rules.
- **Storage** — localStorage/sessionStorage/IndexedDB keys and their shapes, cookies (name/domain/SameSite/HttpOnly).
- **Environment variables** — every `process.env.*`, `import.meta.env.*`, or config-file key, plus its purpose and example value.
- **Security posture** — CSP, CORS assumptions, XSS/CSRF protections, secret handling.
- **PWA** — manifest, service worker, offline behavior, install prompts, push notifications.
- **i18n / a11y** — resource bundles, locale detection, ARIA patterns in shared components.
- **Build/tooling** — bundler, dev server, HMR, path aliases, code-splitting.

Take notes as you go; you will inline these into the spec.

### 3. Enumerate every API call

This deserves its own pass — it is the most-often-incomplete section.

- Search the entire `src/` (or equivalent) for HTTP verbs: `\.get\(`, `\.post\(`, `\.put\(`, `\.patch\(`, `\.delete\(`, `fetch\(`, `useQuery`, `useMutation`, and any project-specific request helper (find it first, then grep for it).
- For each call record: **method**, **URL/path template**, **request body/params/query shape** (TypeScript type, JSON schema, or example object), **response shape**, **call site (file:line)**, and **what user action triggers it**.
- Group by domain (Auth, User, Order, …) in the final spec.
- If a generated OpenAPI client exists, reconcile against it — but list only endpoints the app *actually calls*, not every endpoint the client declares.

### 4. Draft required diagrams (Mermaid preferred)

At minimum:

- **Authentication flow** — sequence diagram: user → app → auth provider → app → API.
- **Routing** — flowchart of route tree with guards annotated.
- **Primary user flows per role** — one sequence or flowchart per role (admin, standard user, guest, …). Identify roles from the auth/permission model in step 2.
- **State machines** — any wizard, multi-step form, or status machine with more than 3 states. If none exist, say so explicitly rather than omitting the section.

Test each Mermaid block by rendering it mentally: `flowchart`/`sequenceDiagram`/`stateDiagram-v2` headers, no unclosed brackets, node IDs consistent.

### 5. Write the spec

Use this outline. Do not reorder without reason.

```markdown
# <App Name> — Front-End Implementation Specification

**Generated:** <YYYY-MM-DD>
**Purpose:** Hand to a developer + AI coding assistant to plan and build the app. Self-contained — no external references.

## 1. Overview
<2–4 paragraphs: what the app does, who uses it, why it exists.>

## 2. Suggested Tech Stack (Not Prescriptive)
<Current stack as a starting point. Explicit note: implementing team chooses.>

## 3. Roles & Permissions
<Every role. What each can do. Permission model.>

## 4. Authentication
<Provider, flow diagram, token storage, refresh, logout, error handling.>

## 5. Routing
<Route table: path | component | guard | lazy | notes. Diagram.>

## 6. Pages
<One subsection per page. For each: purpose, fields, copy, empty/error/loading states, validation, actions, API calls made.>

## 7. State Management
<Store shape, slices, action taxonomy, side effects, persistence, middleware.>

## 8. API Reference
<Every endpoint. Grouped by domain. Method, path, request, response, call sites.>

## 9. Storage
<localStorage / sessionStorage / IndexedDB / cookies. Keys, shapes, TTLs.>

## 10. Environment Variables
<Name, purpose, example, required?, secret?.>

## 11. Security Requirements
<CSP, CORS, XSS/CSRF, secret handling, session handling, logging PII posture.>

## 12. PWA / Offline
<Manifest, service worker, offline behavior. If none, say so.>

## 13. Internationalization & Accessibility
<Locale strategy, resource bundles, a11y baseline.>

## 14. User Flows (per role)
<Diagrams from step 4.>

## 15. State Machines
<Diagrams from step 4. If none, say "None non-trivial identified.">

## 16. Non-Functional Requirements
<Performance budgets, browser support, bundle-size targets. Pull from the current codebase if defined; otherwise mark as "team to define".>

## 17. Acceptance Criteria
<Per page and per flow: what must be true for it to be considered built.>

## 18. Glossary
<Every domain term used in this doc.>
```

Write in complete sentences. Do not use jargon without defining it in the Glossary. Every "the X flow does Y" statement should be verifiable against the code you read.

### 6. Verification Pass 1 — API completeness

Re-grep the codebase for every HTTP method and request helper. For each hit, confirm the endpoint appears in section 8 with all required fields (method, path, request, response, call sites). List any misses; fix them; re-run this pass until zero misses.

### 7. Verification Pass 2 — No external references

Grep the finished spec for these red flags:
- `see also`, `refer to`, `documented in`, `as described in`
- Relative or absolute paths to other files in the repo (`docs/…`, `README`, `../…`, `/wiki/…`)
- Ticket references (`JIRA-`, `#123`) unless inlined with their full content
- Bare URLs to internal systems

Every hit must be either removed or replaced with the actual inlined content. Re-run until zero red flags.

### 8. Verification Pass 3 — Buildability

For each page in section 6 and each flow in section 14, ask: could a developer + AI implement this without asking anyone a question? For each page, confirm the spec explicitly states:
- Every field rendered
- Every button/action and what it triggers (API call, navigation, state change)
- Loading state
- Empty state
- Error state (both validation errors and network errors)
- Success feedback

List any page missing any of these; fill in the gap from the code, or add it to the "Open Questions" section if the codebase itself is silent.

### 9. Open questions

After the three passes, list every question that could not be answered from the code alone. Group by section. Format:

```markdown
## Open Questions

### Section 4 — Authentication
- Q1. Refresh-token rotation policy is not encoded in the client; is the backend rotating on every refresh, or only on session boundary?

### Section 11 — Security
- Q2. CSP is set by the hosting server, not the app. What is the production CSP?
```

Do not close out the skill without emitting this list — even if it's `None. All requirements were derivable from the code.`

### 10. Hand-off

Print:

```
Spec generated.
- File: <full path, or "inline above">
- API endpoints enumerated: <N>
- Diagrams: <N>
- Open questions: <N>

Review the "Open Questions" section before treating the spec as final.
```

## Notes

- If the codebase is large (>500 source files), spawn `Explore` agents in parallel for step 2 — one per subsystem (routing, state, requests, auth, pages). Do NOT let an agent write to the spec file; only you (the main loop) write, so all sections stay coherent.
- If you find generated code (OpenAPI clients, GraphQL codegen), note the generator config in section 8 but do not include every generated type verbatim — inline only the shapes the app actually uses.
- Never invent an endpoint, field, or role. If the code doesn't say, it goes in Open Questions.
- The output is one file. Do not split into multiple files even if the app is large — this violates the self-contained rule.
- Do not commit the file. The user reviews and commits themselves.

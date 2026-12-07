# DevKit — Product Brief

| | |
|---|---|
| **Status** | Approved — 2026-12-07 |
| **Owner** | Prateek |
| **Jira** | [DEV space](https://prateekg-dev.atlassian.net/jira/software/projects/DEV) |
| **Last updated** | 2026-12-07 |

---

## 1. Problem

Developers keep their working knowledge scattered across many tools:

- Code snippets in VS Code or Notion
- AI prompts in chat histories
- Context files buried inside projects
- Useful links in browser bookmarks
- Docs in random folders
- Commands in `.txt` files
- Project templates in GitHub gists
- Terminal commands lost in shell history

Finding the right thing at the right moment is slow, and useful material gets lost.

## 2. Vision

**DevKit is one fast, searchable home for everything a developer reuses** — snippets, prompts, notes, commands, links and files — organised into collections and enhanced with AI.

## 3. Target users

| Persona | Need | Typical items |
|---|---|---|
| **Everyday Developer** | Grab a snippet, command or link in seconds | Snippets, commands, links |
| **AI-first Developer** | Keep prompts, context files, workflows and system messages | Prompts, files, notes |
| **Content Creator / Educator** | Store code blocks, explanations and course notes | Snippets, notes, images |
| **Full-stack Builder** | Collect patterns, boilerplates and API examples | Snippets, notes, links |

## 4. Goals and non-goals

**Goals (v1)**
- Create, find and reuse any item in under 5 seconds.
- Organise items flexibly (an item can live in many collections).
- Search that works across titles, content, tags and types.
- Useful AI assistance on top of the user's own content.

**Non-goals (v1)**
- Team/shared workspaces and permissions.
- Native desktop app, browser extension or VS Code extension.
- Real-time collaborative editing.
- Mobile-first design (responsive web is enough).

## 5. Functional requirements

### A. Items and item types
- **FR-A1** Every item has exactly one type.
- **FR-A2** System types (cannot be edited or deleted):

  | Type | Kind | Plan |
  |---|---|---|
  | snippet | text | Free |
  | prompt | text | Free |
  | note | text | Free |
  | command | text | Free |
  | link | url | Free |
  | file | file | **Pro** |
  | image | file | **Pro** |

- **FR-A3** Each type has a kind: `text`, `url` or `file`, which decides its editor and storage.
- **FR-A4** Type pages use plural slugs: `/items/snippets`, `/items/prompts`, `/items/links`, etc.
- **FR-A5** Items can be created and opened quickly in a **drawer**, without leaving the current page.
- **FR-A6** Text items use a **Markdown editor** with code highlighting.
- **FR-A7** Users can create **custom types** *(later release — see §8)*.

### B. Collections
- **FR-B1** Users can create, rename and delete collections.
- **FR-B2** A collection can hold items of any type.
- **FR-B3** An item can belong to **many** collections (many-to-many).
- **FR-B4** Users can add/remove an item to/from multiple collections at once.
- **FR-B5** An item shows which collections it belongs to.

### C. Search
- **FR-C1** One search box covering **titles, content, tags and types**.
- **FR-C2** Filter results by type, tag and collection.
- **FR-C3** Results return fast enough to feel instant (see NFR-1).

### D. Authentication
- **FR-D1** Sign up / sign in with **email and password**.
- **FR-D2** Sign in with **GitHub OAuth**.
- **FR-D3** Every item, collection and file is private to its owner.

### E. Productivity features
- **FR-E1** Favourite items and collections.
- **FR-E2** Pin items to the top of lists.
- **FR-E3** "Recently used" list.
- **FR-E4** Import code from a file into a new item.
- **FR-E5** Upload files and images for file-kind types (Pro).
- **FR-E6** Export data (JSON and Markdown first; more formats later).
- **FR-E7** Dark mode, **on by default**, with a light-mode toggle.

### F. AI features
- **FR-F1** Suggest tags for an item.
- **FR-F2** Summarise an item.
- **FR-F3** "Explain this code" for snippets and commands.
- **FR-F4** Prompt optimiser for prompt items.
- **FR-F5** AI output is always a *suggestion* the user accepts or edits — never saved silently.

## 6. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | Search results in < 300 ms (p95) for a library of 10k items. |
| NFR-2 | Item drawer opens in < 200 ms. |
| NFR-3 | All data is scoped per user; no cross-user reads possible (enforced in the data layer and tested). |
| NFR-4 | Accessible: keyboard navigable, WCAG 2.2 AA colour contrast in both themes. |
| NFR-5 | Secrets only in environment variables; never committed. |
| NFR-6 | Automated tests run in CI on every pull request; `main` is always deployable. |
| NFR-7 | **Database schema changes happen only through versioned migrations**, applied first in dev and then in prod. `prisma db push` and manual schema edits are forbidden. |

## 7. Technology stack (proposed)

| Area | Choice | Notes |
|---|---|---|
| Framework | Next.js 16, React 19, TypeScript | One repo; SSR pages; route handlers / server actions for the backend |
| Database | Neon (serverless PostgreSQL) | Separate branches for dev and prod |
| ORM | Prisma 7 | Migrations only (`prisma migrate`). Confirm Neon driver adapter setup against current Prisma 7 docs |
| Auth | NextAuth (Auth.js) v5 | ⚠️ See open question Q1 |
| File storage | Cloudflare R2 | Direct-to-R2 uploads with signed URLs |
| Caching | Redis | **Deferred** — add only if measurements show we need it |
| Search | PostgreSQL full-text search | Start simple; revisit if NFR-1 is not met |
| AI | Claude API | Model choice per feature in an ADR |

Each significant choice gets an **Architecture Decision Record** in `docs/adr/`.

## 8. Release plan

| Milestone | Scope | Outcome |
|---|---|---|
| **M0 — Foundations** | Repo, CI, lint/test setup, Neon + Prisma + first migration, app shell, dark mode | Empty app deploys from `main` |
| **M1 — Auth** | Email/password, GitHub OAuth, protected routes | Users can sign in |
| **M2 — Items core** | System types, item CRUD, drawer, Markdown editor, `/items/[type]` pages | Users can save and reuse text and link items |
| **M3 — Collections** | Collections CRUD, many-to-many membership | Users can organise items |
| **M4 — Find fast** | Search, tags, filters, favourites, pins, recently used | Users find anything in seconds |
| **M5 — AI** | Auto-tags, summaries, explain code, prompt optimiser | AI helps users work with their content |
| **M6 — Files & Pro** | R2 uploads, file/image types, Pro gating | Pro users can store files |
| **M7 — Import/Export** | Import code from file, export JSON/Markdown | Users can bring data in and take it out |
| **Later** | Custom types, billing, Redis, more export formats | — |

## 9. Jira epics

| Epic | Milestone |
|---|---|
| [DEV-1](https://prateekg-dev.atlassian.net/browse/DEV-1) · Platform foundations | M0 |
| [DEV-2](https://prateekg-dev.atlassian.net/browse/DEV-2) · Authentication | M1 |
| [DEV-3](https://prateekg-dev.atlassian.net/browse/DEV-3) · Items & item types | M2 |
| [DEV-4](https://prateekg-dev.atlassian.net/browse/DEV-4) · Collections | M3 |
| [DEV-5](https://prateekg-dev.atlassian.net/browse/DEV-5) · Search & discovery | M4 |
| [DEV-6](https://prateekg-dev.atlassian.net/browse/DEV-6) · AI features | M5 |
| [DEV-7](https://prateekg-dev.atlassian.net/browse/DEV-7) · File storage & Pro plan | M6 |
| [DEV-8](https://prateekg-dev.atlassian.net/browse/DEV-8) · Import & export | M7 |

Stories under each epic will carry acceptance criteria written as *Given / When / Then*.

## 10. Success metrics (personal project)

- Every story merged through a pull request with passing CI and review.
- Test coverage ≥ 80% on business logic (`lib/`, server actions).
- All performance NFRs measured before each milestone is closed.

## 11. Open questions

| # | Question | Recommendation |
|---|---|---|
| Q1 | The Auth.js (NextAuth) project has moved to maintenance under the Better Auth team. Stay on NextAuth v5 or use Better Auth? | Decide in **ADR-0003** after checking current docs. Leaning Better Auth for a new project. |
| Q2 | How is "Pro" granted in v1, before billing exists? | An `isPro` flag on the user, set manually. Billing (e.g. Stripe) later. |
| Q3 | Custom types in v1? | No — ship system types first, design the schema so custom types can be added without a breaking migration. |
| Q4 | Where do we deploy? | Vercel (native Next.js support, preview deployments per PR). |
| Q5 | Which export formats in v1? | JSON (full backup) and Markdown. |
| Q6 | Limits for Free users (item count, AI calls)? | Generous fixed limits; AI calls rate-limited per user. |

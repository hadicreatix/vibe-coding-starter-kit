# Vibe Coding Starter Kit ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)](#)

**Vibe Coding** is software creation directed through natural language, high-context specifications, and strict system rules. When building applications using AI coding assistants like Cursor, Claude Code, GitHub Copilot Workspace, or Windsurf, unstructured prompting leads to hallucinated dependencies, broken regressions, and bloated code. This repository provides tested rule files, specification scaffolds, and structured workflows that keep AI coding tools disciplined, modular, and reliable.

---

## Table of Contents

- [Core Principles](#core-principles)
- [Rule Files (.cursorrules & AGENTS.md)](#rule-files-cursorrules--agentsmd)
- [Specification Prompt Framework](#specification-prompt-framework)
- [Vibe Coding Step-by-Step Workflow](#vibe-coding-step-by-step-workflow)
- [Curated Tool Stack](#curated-tool-stack)
- [Common Traps & Solutions](#common-traps--solutions)
- [How to Use This Kit](#how-to-use-this-kit)
- [Contributing](#contributing)
- [License](#license)

---

## Core Principles

1. **Specs Precede Code:** Never ask an AI to write code before it has confirmed an architectural specification and plan.
2. **Small Context Windows Win:** Feed the assistant only the relevant files rather than entire codebases whenever possible.
3. **Fail Fast with Tests:** Require the assistant to generate unit or end-to-end tests alongside implementation code.
4. **Immutability of Working Features:** Instruct the model never to touch working modules without explicit approval.

---

## Rule Files (.cursorrules & AGENTS.md)

AI coding agents parse local configuration files in your repository root to determine code style, security constraints, and execution boundaries.

### Essential Rule Directives

- **Architecture Guardrails:** Direct the AI to follow domain-driven folder layouts (e.g., separating components, hooks, services, and types).
- **Conciseness Protocol:** Silence conversational fluff ("Sure, I would be happy to help!") so the output window focuses strictly on code diffs.
- **Modern Syntax Enforcer:** Explicitly lock runtime versions (e.g., TypeScript 5+, Next.js App Router, Tailwind CSS v4, Python 3.12+).
- **Verification Command:** Force the model to finish every task by running linting and typecheck commands (`npm run build`, `pytest`, `cargo check`).

*See `templates/.cursorrules` in this repo for a drop-in file you can customize.* 

---

## Specification Prompt Framework

Before prompting code generation, fill out a three-stage specification prompt:

```markdown
### 1. Goal & User Flow
Build [Feature Name]. The user lands on [Page], triggers [Action], and sees [Result].

### 2. Constraints & Tech Stack
- Runtime: Next.js 15 (App Router), TypeScript, Tailwind CSS, Supabase.
- State: Server Components by default; Client Components only for interactivity.
- Safety: Handle loading states, 404s, and database errors gracefully.

### 3. Acceptance Criteria
- [ ] Database migration file created and typed.
- [ ] API endpoint validated with Zod schema.
- [ ] UI rendered with responsive layout.
- [ ] Zero TypeScript or linter errors.
```

---

## Vibe Coding Step-by-Step Workflow

1. **Phase 1: Spec Generation**  
   Use an LLM reasoning model to write the architecture spec from your one-sentence idea. Review and edit the markdown spec manually.
2. **Phase 2: Database & Types**  
   Instruct the assistant to generate database migrations, schemas, and shared types first. Run the migration and verify table outputs.
3. **Phase 3: Core API / Backend Logic**  
   Generate the backend endpoints, data loaders, and validation schemas. Validate endpoints with simple automated tests or curl calls.
4. **Phase 4: Component Scaffolding**  
   Generate bare-bones UI components with simulated data to verify layout and interactions before hooking up state.
5. **Phase 5: Wire-Up & Refine**  
   Connect backend handlers to front-end states. Run the compiler after every individual component wire-up.
6. **Phase 6: Verification & Cleanup**  
   Instruct the model to audit its own git diff for unused imports, debug console statements, and redundant packages.

---

## Curated Tool Stack

- [Cursor](https://www.cursor.com) — AI-native code editor built on VS Code with indexing, inline editing, and rules integration.
- [Claude](https://claude.ai) — High-performing model for long-context architecture planning and complex refactoring.
- [GitHub Copilot](https://github.com/features/copilot) — Real-time autocomplete and workspace pull request analysis.
- [v0 by Vercel](https://v0.dev) — Rapid generative UI prototyping with Tailwind CSS and React Server Components.
- [Supabase](https://supabase.com) — Open-source Firebase alternative providing instant Postgres databases, authentication, and row-level security.
- [Biome](https://biomejs.dev) — Fast formatter and linter for JavaScript and TypeScript that keeps AI code changes clean.

---

## Common Traps & Solutions

| Trap | Why It Happens | The Solution |
| :--- | :--- | :--- |
| **Phantom Dependencies** | The AI imports npm packages that don't exist or are obsolete. | Add `"Do not install external libraries without explicit confirmation"` in your rules. |
| **Silent Regressions** | AI rewrites entire files to fix one bug, deleting existing handlers. | Use small focused prompts; demand unified diffs rather than full-file replacements. |
| **Context Rot** | Chat thread is 40 messages long; assistant starts hallucinating. | Clear the chat session after each completed milestone in the spec. |
| **Looming Build Errors** | You accept 10 AI edits in a row without compiling. | Run `npm run check` or equivalent command after every single generation step. |

---

## How to Use This Kit

1. Copy `templates/.cursorrules` to the root folder of your project.
2. Open `templates/SPEC_TEMPLATE.md` and complete the three sections for your feature.
3. Paste the completed spec into your AI assistant in Agent mode.
4. Review and test every code modification before running `git commit`.

---

## Contributing

Contributions are welcome! If you have refined rules for specific languages (Go, Rust, Swift, Python) or prompt blueprints that consistently produce cleaner code, please open a pull request or submit an issue.

---

## License

Released under the [MIT License](LICENSE).
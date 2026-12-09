# Docs Index

Use this to find the right link to give a customer when their question isn't fully covered by the other references. All URLs are under `https://forteplatforms.com/docs/`.

| Topic | URL path | What it covers |
|---|---|---|
| 5-minute deploy quickstart | `getting-started/quickstart` | CLI installation (Homebrew, curl, binaries), `forte login`, create project → service → first deploy |
| Using AI with Forte | `getting-started/using-ai` | Agent plugin/skill install for Claude Code, Codex, and Cursor |
| What is a project? | `core-concepts/projects` | Isolation, unlimited free projects, staging vs production pattern |
| Client-side vs server-side API | `core-concepts/api-surfaces` | `forte.users.*` vs `forte.projects.*`, credential safety, choosing the right surface |
| What is a service? | `core-concepts/services` | GitHub-backed containerized deploys, permanent HTTPS endpoint, auth path exclusions, injected env vars |
| What is a website? | `core-concepts/websites` | GitHub-backed front-end deploys, build configuration, framework auto-detection, public URL on `sites.tryforte.dev` |
| What is an action? | `core-concepts/actions` | Background + scheduled work (replaces in-process schedulers), one-time vs cron, 120s limit, chunking/chaining larger jobs, retries, invocations, trusted-request headers (beta) |
| Managed databases | `databases` | Postgres (open beta) & MongoDB-compatible (closed alpha), connecting to services, sizing, limits, pricing |
| Sandbox (test) mode | `core-concepts/sandbox-mode` | Create-time-only immutable test projects, hard-delete, contact overrides, Stripe test mode |
| SDKs (install + first call) | `core-concepts/sdks` | TS/Python/Java install, client creation, common use cases, custom attributes |
| User model | `core-concepts/users` | User states, attributes, lifecycle overview |
| End-user authentication | `users/authentication` | Google OAuth, OTP (email/SMS) login, reCAPTCHA |
| Password sign-in & reset | `users/passwords` | Password login, strength rules, change, reset modes, error codes |
| Contact method verification | `users/contact-methods` | OTP flows, 6-digit codes, resend rules, expiry, reclaim |
| Welcome message | `core-concepts/users/authentication#welcome-message` | Per-channel on/off toggles (Google, Email, SMS), when it sends, customizing it, `sendWelcomeMessage: false` opt-out, on-demand `forte-welcome` send |
| Email templates & notification customization | `core-concepts/users/email-templates` | Custom named email templates (Mustache, lists), sending by name; customizing built-in verification, welcome, login OTP, invite, and password-reset messages |
| Session tokens | `users/sessions` | Token format, 365-day default, renewal, logout |
| User administration | `users/administration` | Active/Suspended/Deleted states, audit trail |
| Deploying services | `guides/deploying-services` | Full build pipeline, Dockerfile auto-detection, build timeout, GitHub status |
| Deploying websites | `guides/deploying-websites` | Step-by-step website deploy flow, framework auto-detection, build configuration overrides |
| Creating payments | `guides/creating-payments` | Preview vs create, choosing methods (card/ACH), Stripe Elements, off-session charges, refunds, payment triggers, compliance |
| Subscriptions | `guides/creating-subscriptions` | Monthly/yearly billing, renewals, grace periods, cancellation, subscription triggers |
| Checkout | `guides/checkout` | One charge for one-time items and up to 10 subscriptions, previews, tax addresses, triggers, per-line refunds |
| ACH direct debit | `guides/ach-direct-debit` | Accept bank-account payments, instant vs microdeposit verification, async settlement & states, saving a bank account, off-session charges |
| Creating actions | `guides/creating-actions` | Registering a scheduled/one-time URL call, testing with invoke-now, viewing invocations (beta) |
| Local proxy testing | `guides/testing-locally` | `forte proxy` setup, LAN testing on mobile (services only) |
| Monitoring | `guides/monitoring` | Log viewing and metrics from the Forte dashboard |
| Forte Metrics (closed alpha) | `metrics` | Custom metrics: types, bulk write API, limits, retention |
| Migrate from Prometheus | `metrics/prometheus` | Prometheus adapters for Node.js, Python, Java/Micrometer; flush behavior; type mapping; blocking `/metrics` |
| Querying metrics | `metrics/querying` | Metric Explorer, query API, statistics, periods, MCP tools |
| Monorepo setup | `guides/monorepo` | Deploying one service out of a monorepo |
| Pricing | `pricing` | Free tier, limits |

DNS hosting and buying a domain don't have a `/docs/` page yet — point customers to the Help Center at
[forteplatforms.com/help/deployments/dns-hosting](https://forteplatforms.com/help/deployments/dns-hosting)
(and see `references/dns.md`).

When in doubt, link to [forteplatforms.com/docs](https://forteplatforms.com/docs) and let the customer navigate.

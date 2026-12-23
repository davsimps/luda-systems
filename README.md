# Luda Systems

An outbound engine for B2B sales. It finds companies with a reason to hear from you, finds the right person to contact, drafts a short personalized email with AI, checks it, and sends it once a person approves.

I built it in 2026 for Luda, the company I co-founded, and we used it to run our own outbound.

The code is private. This repo is a walkthrough of what it does and how it's built. I'd be happy to demo it live.

<!-- Add a Loom walkthrough link here -->

![An approved email draft that passed 20 checks](screenshots/approved-draft.png)

_Screenshots are from demo mode: the companies, people and AI output are all simulated._

## How it works

1. **Find the signal.** Finds companies that recently posted a sales role (TheirStack). Each target customer profile has its own filters: job titles, countries, seniority, excluded industries.
2. **Find the contact.** Looks up the decision-maker at each company (Apollo).
3. **Research and score.** Gathers context on the company and scores the fit.
4. **Draft.** AI writes a short email from a playbook. Every draft has to pass up to 20 hard checks, like length, subject line format, one question only, and never repeating back what the company does.
5. **Approve.** A person approves the exact version. If the text or the recipient changes after approval, the approval is voided.
6. **Send.** One at a time or in small batches through Smartlead. Every email is checked again right before it goes out.
7. **Manage replies and opt-outs.** Replies, bounces and unsubscribes flow back in automatically. Opt-outs and bad addresses go on the do-not-contact lists.

![Lead Review: companies found by the hiring search, with their contacts](screenshots/lead-review.png)

![One lead, from hiring signal to research to review](screenshots/signal-research.png)

## Safety built in

- **Kill switch** per workspace and **pause** per campaign
- **Deliverability monitor:** sends a Telegram alert if bounce or unsubscribe rates cross a threshold
- **Bounce handling:** sorts hard and soft bounces and blocks bad addresses across all workspaces
- **Separate workspaces:** each workspace has its own target profiles, offer and sending campaign, and can never send through another workspace's campaign

## On the roadmap

**Automatic funding and executive-hire signals.** The playbooks for both are already built, but today those signals are added by hand. The next step is a data source that finds them automatically, the way hiring signals work now.

![Hiring, funding and executive-change playbooks running side by side](screenshots/executions.png)

## Stack

TypeScript · Next.js · Supabase (Postgres) · Vercel · Claude API · TheirStack · Apollo · Smartlead · Telegram

Built entirely with Claude Code.

## What I learned

- **Start with sending one real email.** My first version tried to do everything. Shipping the smallest working path first, then adding to it, is what got it live.
- **Deliverability matters more than copy.** Bounces, warm-up, plain-text mode and unsubscribe handling determine whether a great email even lands.
- **Guardrails make automation safe.** Hard checks, approvals locked to the exact text, and a kill switch made me comfortable letting it send emails to actual prospects.

## Status

Paused in December 2026 to focus on my next role.

[davsimps.com](https://davsimps.com) · [LinkedIn](https://linkedin.com/in/davsimps)

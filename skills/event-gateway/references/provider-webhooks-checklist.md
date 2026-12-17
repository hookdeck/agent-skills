# Provider webhooks checklist

When the user is receiving webhooks from a **specific provider** (Stripe, Shopify, Chargebee, GitHub, Paddle, Twilio, etc.), complete this checklist **before** scaffolding the handler. The goal is to use the **constructs provided by the provider's SDK** (e.g. Stripe's `constructEvent`, Shopify's HMAC verification)—not only `JSON.parse`.

## What's in webhook-skills

- **Repo:** [hookdeck/webhook-skills](https://github.com/hookdeck/webhook-skills)
- **Contents:** One folder per provider under `skills/` (e.g. `stripe-webhooks`, `shopify-webhooks`, `chargebee-webhooks`). Each has:
  - `references/verification.md` — provider signature verification and event construction using the provider's SDK
  - `examples/express/`, `examples/nextjs/`, `examples/fastapi/` — runnable examples
- **List skills:** `npx skills add hookdeck/webhook-skills --list` prints the skill names and exits without installing anything.
- **Read one without installing:** each skill's files are in the repo at `skills/<provider>-webhooks/` (e.g. [stripe-webhooks](https://github.com/hookdeck/webhook-skills/tree/main/skills/stripe-webhooks)).
- **Install one (only with the user's OK):** `npx skills add hookdeck/webhook-skills --skill <provider>-webhooks` (e.g. `<provider>` = `stripe`, `shopify`).

### Ask before installing

Installing a skill changes the user's agent setup, so recommend it and let the user decide. Run the install command only after the user says yes, and don't add `-y` (skip prompts) or `-g` (install for every project): the user may prefer to run the command themselves and choose where the skill goes. Reading the provider skill from the repo doesn't need an install, so the work doesn't wait on the user's answer.

## Checklist (complete before writing handler code)

When a provider is named, complete in order:

- [ ] **Check the provider skill exists:** Run `npx skills add hookdeck/webhook-skills --list` and look for `<provider>-webhooks` (e.g. `stripe-webhooks`). If it isn't listed, the provider isn't in webhook-skills yet: tell the user, and use the provider's own docs for verification.
- [ ] **Read the provider skill:** Open that skill's `references/verification.md` and the framework example (e.g. `examples/express/`), from the installed skill or from the [webhook-skills repo](https://github.com/hookdeck/webhook-skills). Use the **provider's recommended method** for signature verification and event construction (e.g. Stripe SDK `constructEvent`, Shopify HMAC). Do not only parse the JSON body.
- [ ] **Recommend the skill to the user:** e.g. "For Stripe webhooks, I recommend installing the stripe-webhooks skill from webhook-skills for correct signature verification and event construction. Shall I run `npx skills add hookdeck/webhook-skills --skill stripe-webhooks`, or would you like to run it yourself?" Install only if the user says yes.
- [ ] **Handler design:** Verify Hookdeck signature first (this skill), then use the provider skill's method to verify the provider signature and construct the event. Do not use only `JSON.parse(req.body)` for provider payloads — use the SDK constructs (e.g. Stripe `constructEvent`) so events are typed and signatures are verified.

## Generic guidance

This applies to **all** providers in webhook-skills. Use the constructs provided by each provider's SDK (Stripe's `constructEvent`, Shopify's HMAC verification, Chargebee's auth, etc.). Keep guidance in skills generic: refer to "provider SDK verification and event construction" and use Stripe or Shopify only as examples.

## After development: going to production

When the user has finished local development and is ready to deploy:

- [ ] **Choose a production path:** **(1) Same project:** Use the same Hookdeck project and connections; update the **Destination** to the production HTTPS endpoint (e.g. `https://api.example.com/webhooks`) via the [Dashboard](https://dashboard.hookdeck.com) or [API](https://hookdeck.com/docs/api). **(2) New project:** Create a [new project](https://hookdeck.com/docs/projects) in Hookdeck and duplicate the setup (Sources, Connections) with Destinations pointing to production HTTPS. In both cases handler code (including Hookdeck and provider verification) is unchanged.
- [ ] **Point to production considerations:** Before going live, direct the user to Hookdeck docs: [rate limiting / max delivery rate](https://hookdeck.com/docs/destinations), [configuring retries](https://hookdeck.com/docs/retries), and [issue triggers & notifications](https://hookdeck.com/docs/issue-triggers) ([Issues](https://hookdeck.com/docs/issues)). The [Receive webhooks quickstart — Deliver to production](https://hookdeck.com/docs/use-cases/receive-webhooks/quickstart#deliver-to-your-production-webhook-endpoint) section and the linked Destinations, Retries, and Issue triggers docs are the source of truth.
- [ ] **Reference:** This skill's production summary: [SKILL.md](../SKILL.md) (Quick Start → Production) and [01-setup.md](01-setup.md) (Branching by Use Case → Production).

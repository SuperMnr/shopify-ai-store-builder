# Build a Custom Shopify Store with One Prompt (Claude Code, Codex & Antigravity)

A beginner-friendly starter built on Shopify's official **Horizon** theme, pre-wired with `AGENTS.md`, `DESIGN.md`, local `@shopify/cli`, and the official **Shopify Dev MCP**. Works with **Claude Code**, **OpenAI Codex**, and **Google Antigravity**.

---

## Step 1 — Create Your Shopify Store First

👉 **[Start your Shopify trial ($1/month promo) here](https://shopify.pxf.io/c/8424322/2974326/13624?partnerpropertyid=9296200)**

> *Affiliate disclosure: As a Shopify Affiliate, I earn a commission if you sign up through this link at no extra cost to you.*

Copy your store domain after signup (e.g. `your-brand.myshopify.com`).

---

## Step 2 — Setup (Choose Easy or Manual)

**Prerequisite:** [Node.js 18+](https://nodejs.org/) and Git installed.

### Easy Way (No terminal commands to memorize)
Open **Claude Code**, **Codex**, or **Antigravity** anywhere and paste:
```text
Clone https://github.com/YOUR_USERNAME/shopify-ai-store-builder into ./my-shopify-store, run npm install inside it, and tell me the exact command to cd into that folder and restart my agent.
```
Then run the `cd my-shopify-store` command it gives you and restart your AI agent inside that folder so the Shopify MCP server loads cleanly.

### Manual Way (30 seconds)
```bash
git clone https://github.com/YOUR_USERNAME/shopify-ai-store-builder.git
cd shopify-ai-store-builder
npm install
npx shopify store auth --store your-brand.myshopify.com
```

*(Optional recommended official plugins for your agent:)*
- **Claude Code:** `claude plugin install shopify-ai-toolkit@claude-plugins-official`
- **Codex:** `codex plugin add shopify@openai-curated`
- **Antigravity:** `agy plugin install https://github.com/Shopify/shopify-ai-toolkit`

---

## Step 3 — Paste the Master Prompt

Open your AI agent inside the project folder and paste (replace `[...]`):

```text
Read AGENTS.md, DESIGN.md, and the store-builder skill before making any changes.

Build a high-end, editorial Shopify store on my connected store [your-brand.myshopify.com] for the niche: [e.g., specialty pour-over coffee gear].

Brand name: [e.g., KOVA Brew]
Store language: [English]
Currency: [USD]

Requirements:
1. Set up a cohesive color scheme and typography system in config/settings_data.json following DESIGN.md.
2. Customize the Horizon templates (templates/index.json and templates/product.json) with clean, conversion-focused sections—no generic dropshipping badges, no fake urgency, and no fake reviews.
3. Use the Shopify Dev MCP to validate GraphQL schemas, then create 3 realistic products and 1 featured collection using `npx shopify store execute --allow-mutations`.
4. Validate the entire theme with `validate_theme` via the Shopify Dev MCP and fix any Liquid or JSON issues.
5. Start the live preview with `npx shopify theme dev --store [your-brand.myshopify.com]` and share the preview link with a short summary.
```

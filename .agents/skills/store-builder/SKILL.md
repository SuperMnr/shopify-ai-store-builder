---
name: store-builder
description: "Use whenever the user asks to create, design, brand, or launch a complete Shopify storefront using Horizon."
---

# Skill: Signature Shopify Store Builder

## Execution Steps
1. **Read specs first:** Read `AGENTS.md` and `DESIGN.md`.
2. **Confirm inputs:** Extract or ask for the `.myshopify.com` domain, brand name, niche, language, and currency.
3. **Authenticate:** Ensure `node_modules` exists (`npm install`), then run `npx shopify store auth --store <domain>` if needed.
4. **Design system:** Configure `config/settings_data.json` (`color_schemes`, typography, spacing, border radius) per `DESIGN.md`.
5. **Catalog via GraphQL:** Inspect Admin GraphQL input shapes with the `shopify-dev` MCP (`validate_graphql_codeblocks`), then create 3 rich products + 1 featured collection using `npx shopify store execute --allow-mutations`.
6. **Build templates & sections:** Edit `templates/index.json` and `templates/product.json` to wire the collection and products cleanly. Create up to 2–3 custom Horizon sections/blocks with valid `{% schema %}` definitions so everything stays editable in the Shopify Theme Editor.
7. **Validate:** Run `validate_theme` via the `shopify-dev` MCP and fix every Liquid or JSON error.
8. **Launch preview:** Run `npx shopify theme dev --store <domain>` and return the live preview link plus clear next steps for uploading real product photography.

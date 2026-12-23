# Phi Longevity Form Kit

A paid tool for AI agents. Hospitals often will not release or discuss medical records until their own form is signed. This gets an agent
that hospital's own medical-records release form (HIPAA authorization), with where to send it, who may sign, which papers to include and
what gets it rejected.

- **Price:** $1.00 in USDC on Base per hospital, paid with x402. Charged only if the form is confirmed to belong to that hospital or its health system.
- **Free tools:** `check_office` (is it ready, and the price), `get_order` (collect a slow order), `report_result` (say what the hospital did;
  a full-price kit earns $0.50 off the next one).
- **Send only** the hospital's name, city and state. Details about a person are refused and not kept.
- **Best for** hospitals and health systems in the US. Clinics often cannot be confirmed, and then there is no charge.
- This reports what the hospital's own form says. It is not legal advice.

Connect: `https://form-kit-564052755177.us-central1.run.app/mcp` (remote MCP, streamable HTTP, no sign-in).
Questions: support@philongevity.com

Published to the official MCP Registry by `.github/workflows/publish-form-kit.yml` whenever this `server.json` changes on main.

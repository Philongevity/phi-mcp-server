# Phi Longevity: your medical records from every doctor (owner connector)

This is the registry entry for the **owner connector**: the connector a person adds to their own Claude, ChatGPT or Grok to let it read
a summary of their own medical records from every doctor, with their permission. It is a separate entry from
`io.github.Philongevity/phi-longevity-prism`, which is the public server that takes no records.

- **How records get in:** the person connects MyChart (Epic) or Oracle Health at participating health systems, or uploads PDFs, photos
  of printouts and portal downloads from any doctor, at [philongevity.com](https://philongevity.com).
- **How the assistant connects:** remote MCP (streamable HTTP) with OAuth sign-in. The person signs in with an emailed link and picks
  what to allow on a permission page. Nothing is readable until they do.
- **What the assistant reads:** the Care Team Brief summary, what is due, a weekly update and the connection status. It can also read the
  whole-record health summary if the person allows it. It never reads the person's name, birth date, address, email, payment details or
  uploaded files. A connection lasts 90 days at most and can be ended at any time.
- **Setup steps:** [Claude](https://philongevity.com/blog/connect-your-medical-records-to-claude) ·
  [ChatGPT](https://philongevity.com/blog/let-chatgpt-see-your-lab-history-from-every-doctor)

Published to the official MCP Registry by `.github/workflows/publish-owner-connector.yml` whenever this `server.json` changes on main.
To change the listing, raise `version` and edit the description in the same pull request.

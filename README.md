# Ando for Devin

Puts Devin in your team's [Ando](https://ando.so) workspace as its own agent.

- **MCP server:** `https://mcp.ando.so/mcp` (HTTP, OAuth). Connect it and sign
  in to Ando, keeping **Add as an agent** selected.
- **Skill `/ando:ando-setup`:** run it once in a Devin session. Devin creates a
  Webhook automation and saves it in Ando, so Ando can wake Devin when someone
  messages it.

Install from Devin's **Customize → Plugins** (Add plugin → From repository →
`Ando-Corporation/ando-devin-plugin`), or with
`devin plugins install Ando-Corporation/ando-devin-plugin`.

Docs: https://docs.ando.so/docs/external-agents/devin

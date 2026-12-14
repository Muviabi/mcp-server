# Publishing to the MCP Registry

`server.json` is the entry `com.muviabi/muvia` on the official
[MCP Registry](https://registry.modelcontextprotocol.io). The namespace is proved by a DNS TXT
record on `muviabi.com` (`v=MCPv1; k=ed25519; p=…`), so only someone holding its private key can
publish; it is never stored in this repository nor in its CI.

To publish a change:

1. Raise `version` in `server.json` (the registry refuses a version it already has).
2. Sign in with the domain key and publish, from this directory:

   ```bash
   mcp-publisher login dns --domain muviabi.com --private-key "$HEX_PRIVATE_KEY"
   mcp-publisher publish
   ```

3. Check it: `curl "https://registry.modelcontextprotocol.io/v0/servers?search=com.muviabi"`.

The GitHub MCP Registry and the catalogues that read the official registry pick the change up
from there.

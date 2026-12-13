# Ferdiansyah

Security research and integration work on agent and settlement protocols.
Python, TypeScript, Node.js. Foundry when it reaches the contracts.

## Now

Contributing to **[ARL Protocol](https://arlcoin.io)**, verification and public proofs for AI agent
work on Base Mainnet. The work sits in the MCP server and the reference verifier, where an agent
asks for a proof and the tooling has to answer honestly.

[PR #574](https://github.com/armanalabsai/arlcoin.io/pull/574) keeps `npx arl-protocol-mcp` and the
hosted server at `arlcoin.io/mcp` serving the same tool list, and fails CI when the two drift. The
published package had fallen nine tools behind and nothing compared them.

## Selected work

| | |
|---|---|
| [arlcoin.io #574](https://github.com/armanalabsai/arlcoin.io/pull/574) | Tool parity check across the npm package, the repository and the hosted server, with an allowlist that expires itself |
| ARL verifier | Five reports on the reference validator, accepted and fixed upstream with regression tests for each |
| [diansyahferdi.github.io](https://diansyahferdi.github.io) | Focus areas and disclosure policy |

## How I work

- Read the source before writing a line of the report. A finding starts as a hypothesis and ends as
  a runnable case.
- Prove it in the vendor's own harness, then prove the negative: the same input against the fixed
  build has to stop working.
- Coordinated disclosure. Nothing public before the fix is deployed.

## Contact

Through the disclosure channel of the relevant bug bounty programme, or by opening an issue here.

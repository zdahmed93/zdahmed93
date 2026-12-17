# Hi, I'm Ahmed 👋

**Full-stack / AI Engineer** based in France. I build TypeScript and Node.js applications, and
more and more AI agents and the guardrails that keep them safe in production.

## Featured

### [Hotelia](https://github.com/zdahmed93/hotelia): an AI assistant for hotel teams

A web app (Next.js, PWA) and a mobile app (Expo) on one API, with AI agents that propose
actions a human approves: RAG over procedures, text-to-SQL on hotel data, MCP, and switchable
LLM providers.

### [hexgate-sdk-ts](https://github.com/zdahmed93/hexgate-sdk-ts): TypeScript SDK for Hexgate

[Hexgate](https://github.com/HexamindOrganisation/hexgate) is runtime authorization for AI
agents: every tool call an agent makes is checked against a signed policy. I ported its
decision core to TypeScript.

- Loads signed policy bundles, verifies them (Ed25519 signature, sha256 integrity) and refuses
  any bundle that fails, with no silent fallback
- Evaluates the compiled OPA policy with Node's native WebAssembly and combines verdicts across
  a caller's roles
- Makes exactly the same decisions as the Python SDK: 87 parity cases recorded from it,
  384 tests, zero runtime dependencies
- Submitted upstream to the official Hexgate repository:
  [PR #588](https://github.com/HexamindOrganisation/hexgate/pull/588)

## Stack

- **Languages:** TypeScript, JavaScript, Python, Java
- **Web and mobile:** Node.js, React, Next.js, Remix, Expo, Fastify, Spring Boot
- **AI:** LLM agents, RAG, MCP, policy enforcement (OPA, WebAssembly)
- **Tooling:** Docker, GitHub Actions, pnpm, vitest

## Contact

[LinkedIn](https://www.linkedin.com/in/ahmed-zribi-5053bb146/) · [ahmedzribiahmed@gmail.com](mailto:ahmedzribiahmed@gmail.com)

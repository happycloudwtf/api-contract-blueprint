# API Contract Blueprint

A portable [Agent Skill](https://agentskills.io/) for designing and reviewing contracts across REST, GraphQL, gRPC, events, and webhooks. It helps agents specify what consumers can rely on, including what happens when requests time out, versions overlap, or messages arrive twice.

## Install

Copy the `api-contract-blueprint` directory into your agent host’s skills directory, or import it using the host’s skill installer. Keep the directory name and `SKILL.md` unchanged. If your tool has no skill loader, point it to [SKILL.md](SKILL.md) as project context. The skill is plain Markdown with YAML frontmatter; it needs no scripts, packages, network access, or provider-specific tools. To validate a project’s schemas and contracts, use the tooling already available in that project.

## Try it

- **Design a REST write:** “Draft an OpenAPI 3.1 contract for creating exports asynchronously. Clients may lose the response after acceptance. Include status lookup, Problem Details, and a test for a duplicate request.” Look for a documented idempotency scope and lifetime, stable recovery behavior, and a test that proves there is only one durable effect.
- **Review a schema change:** “Our GraphQL API has mobile clients generated from last month’s SDL. Review a new enum value and a response field becoming nullable.” Look for concrete client risks and a rollout or compatibility gate rather than a blanket claim that additions are safe.
- **Specify a webhook:** “Describe `order.cancelled` delivery for partner integrations. Our broker can redeliver and events may arrive out of order.” Look for event identity, durable acknowledgment, signed delivery, retry and replay limits, and tests for duplicates and reordering.

Give the agent the current contract and a known consumer or deployed version when available. Ask for a design, a patch, or an evidence-based review; the skill adjusts the output to match.

## License

[MIT](LICENSE).

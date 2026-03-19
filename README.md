# Agent0 SDK Documentation

This repository contains the documentation for Agent0 SDK, built with [Mintlify](https://mintlify.com).

## About Agent0 SDK

Agent0 is the SDK for agentic economies. It enables agents to register, advertise their capabilities and how to communicate with them, and give each other feedback and reputation signals using blockchain infrastructure (ERC-8004) and decentralized storage.

**Key Features:**
- Agent identity management with ERC-721 NFTs
- MCP and A2A endpoint advertising
- OASF taxonomy support for standardized skills
- Permissionless agent discovery
- Reputation and feedback systems
- x402 payment support
- Subgraph indexing for fast search

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview documentation changes locally:

```bash
npm i -g mint
```

Run the development server at the root of the documentation:

```bash
mint dev
```

View your local preview at `http://localhost:3000`.

## Project Structure

```
/
├── docs.json              # Mintlify configuration
├── index.mdx              # Landing page
├── welcome/               # Getting started guides
├── usage/                 # SDK usage documentation
├── examples/              # Code examples
├── subgraph/              # Subgraph documentation
└── api-reference/         # API reference
```

## AI Tools

Set up AI coding tools to work with Mintlify:

```bash
npx skills add https://mintlify.com/docs
```

## Resources

- [Agent0 Python SDK](https://github.com/agent0lab/agent0-py)
- [Agent0 TypeScript SDK](https://github.com/agent0lab/agent0-ts)
- [ERC-8004 Specification](https://eips.ethereum.org/EIPS/eip-8004)
- [Mintlify Documentation](https://mintlify.com/docs)

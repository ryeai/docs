# Rye docs

This is the Mintlify documentation site for Rye.

Rye secures AI coding agents by supervising local processes, routing model traffic through a policy-aware proxy, and producing audit trails for tools such as Claude Code, Codex CLI, Cursor, and Windsurf.

## Development

Install the Mintlify CLI:

```bash
npm i -g mint
```

Run the local preview from this directory:

```bash
mint dev
```

The preview runs at `http://localhost:3000`.

## Structure

- `docs.json` configures branding and navigation.
- `*.mdx` files define pages.
- `logo/` and `favicon.svg` contain site assets.

## Mintlify AI skill

For Mintlify component knowledge and writing guidance, install the Mintlify skill:

```bash
npx skills add https://mintlify.com/docs
```

See [Mintlify documentation](https://mintlify.com/docs) for component and configuration reference.

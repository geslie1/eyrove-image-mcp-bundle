# EYROVE Image MCP (MCPB bundle)

A local [MCP](https://modelcontextprotocol.io) server that turns any image into an editable prompt.

Point it at a picture and it returns a structured, eight-dimension breakdown - subject, composition, lighting, colour, lens and framing, style, texture, and camera/quality cues - written as a prompt you can edit and reuse. When the file still carries generation metadata (PNG text chunks or EXIF), the original prompt and settings come back as they were.

- Runs locally over **stdio**; no account and no API key for the local tools.
- Works with Claude Desktop, Cursor, VS Code, and any client that loads an MCPB bundle.
- Part of [EYROVE](https://eyrove.com), a free image-prompt library with one-click same-style generation.

## Install

1. Download `eyrove-image-mcp-0.2.1.mcpb` from the latest release.
2. Open it with your MCP client (Claude Desktop: Settings > Extensions > Install from file).
3. Reload the client; the `eyrove` tools appear in the tool list.

## Tools

- `analyze_image` - eight-dimension reading of one image, returned as a prompt plus per-dimension notes.
- `image_to_prompt` - the short path: one image in, one editable prompt out.
- `restore_metadata` - returns embedded generation metadata when the file carries it.

## Requirements

Node.js 20 or newer. Images can be a local path, an http(s) URL, or a base64 payload.

## Links

- Registry entry: <https://registry.modelcontextprotocol.io/?q=eyrove>
- Product: <https://eyrove.com>
- Skill definition: SKILL.md in this repository

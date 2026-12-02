---
name: eyrove-image-mcp
description: Turn any image into an editable prompt with a local MCP server. Use when the task is to reverse-engineer an AI image prompt, describe an image as a reusable prompt, or recover the generation metadata embedded in a file.
---

# EYROVE Image MCP

A local stdio MCP server that reads one image and returns a prompt instead of a paragraph of prose.

## When to use it

- The user hands over an image and asks for "the prompt", "how to remake this", or a style recipe.
- A generated file should be traced back to its original prompt and settings.
- A prompt needs rewriting for a different model, aspect ratio or quality.

## Tools

- `analyze_image` - eight-dimension breakdown (subject, composition, lighting, colour, lens and framing, style, texture, camera and quality cues) returned as a prompt plus per-dimension notes.
- `image_to_prompt` - the short path: one image in, one editable prompt out.
- `restore_metadata` - returns embedded generation metadata (prompt, model, sampler, seed, steps) when a PNG text chunk or EXIF field carries it.

## Install

Download `eyrove-image-mcp-0.2.1.mcpb` from the latest release, open it with the MCP client (or copy it into the client's MCPB directory), then reload the client so the `eyrove` tools appear. Node.js 20+ is required.

## Working rules

- Prefer `restore_metadata` first: if the file carries its own prompt, return that verbatim instead of re-describing the image.
- Keep returned prompts editable, not final: name what each dimension contributes so the user can change one thing at a time.
- Images may be a local path, an http(s) URL or base64; never assume a local filesystem for a URL.
- Quote the tool's own per-dimension notes when the user asks why a wording was chosen.

## Links

- Product and free prompt library: <https://eyrove.com>
- Registry entry: <https://registry.modelcontextprotocol.io/?q=eyrove>

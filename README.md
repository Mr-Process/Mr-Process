<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner.svg" alt="Jonathon Alexander Powell — Founder and Tech, NovaTerra Ventures LLC. Builds in Blood." width="100%">
</picture>

### Hi, I'm Jonathon.

Founder and Tech at [NovaTerra Ventures LLC](https://novaterra-ventures.tech), in Houston, Texas. I build at the edge and on the bench: the Blood language and its project family, agent harnesses on Cloudflare Workers, and firmware for small ESP32 boards.

Most of the work is small on purpose. One job per repo, a test that proves it, and a page that explains it.

## Blood

Blood is the language this work runs in. One repo per idea — a CLI, an HTTP server, an MCP server, an eval scorer — and every project has its own page on the Blood site.

| Project | What it does |
| --- | --- |
| [blood-showcase](https://github.com/Mr-Process/blood-showcase) · [page](https://novaterraventures.digital/showcase/) | Six Blood repos, one binary: lines, json, even, passk, tool, tui. |
| [vein](https://github.com/Mr-Process/vein) · [page](https://novaterraventures.digital/vein/) | Line counter and JSON pretty-printer CLI written in Blood. |
| [pulse](https://github.com/Mr-Process/pulse) · [page](https://novaterraventures.digital/pulse/) | A minimal HTTP JSON agent tool-call loop skeleton in Blood. |
| [artery](https://github.com/Mr-Process/artery) · [page](https://novaterraventures.digital/artery/) | A tiny HTTP server in Blood with two routes and a loopback test. |
| [serum](https://github.com/Mr-Process/serum) · [page](https://novaterraventures.digital/serum/) | MCP server in Blood: `initialize`, `tools/list` and `tools/call`. |
| [plasma](https://github.com/Mr-Process/plasma) · [page](https://novaterraventures.digital/plasma/) | CBOR and MessagePack round-trip checks written in Blood. |
| [fibrin](https://github.com/Mr-Process/fibrin) · [page](https://novaterraventures.digital/fibrin/) | BLAKE3 hash test vectors in Blood. |
| [antibody](https://github.com/Mr-Process/antibody) · [page](https://novaterraventures.digital/antibody/) | A property-based test of `std.sort.sort_by_key`, written in Blood. |
| [sanguine](https://github.com/Mr-Process/sanguine) · [page](https://novaterraventures.digital/sanguine/) | pass@k estimates and usage-total aggregation for LLM evaluation runs. |
| [blast](https://github.com/Mr-Process/blast) · [page](https://novaterraventures.digital/blast/) | Small local models in Blood: BPE tokenizer, dataset tools, embedding index, eval scorer. |
| [ligand](https://github.com/Mr-Process/ligand) · [page](https://novaterraventures.digital/ligand/) | A cited corpus search agent that answers with `[path:line]` citations. |
| [trail](https://github.com/Mr-Process/trail) · [page](https://novaterraventures.digital/trail/) | A hash-chained agent loop journal. |
| [marrow](https://github.com/Mr-Process/marrow) · [page](https://novaterraventures.digital/marrow/) | Stdlib helpers: iterator folds and a byte-builder CSV printer. |
| [corpuscle](https://github.com/Mr-Process/corpuscle) · [page](https://novaterraventures.digital/corpuscle/) | A minimal Blood TUI counter with keyboard handling and a headless test. |

## Agent work on Cloudflare Workers

| Project | What it does |
| --- | --- |
| [warren](https://github.com/Mr-Process/warren) | The rabbit capability rail: a shared, typed capability registry with per-rabbit limits and an audit log. |
| [burrow](https://github.com/Mr-Process/burrow) | The durable rabbit harness: task queue, journaled steps and a resumable agent loop. |
| [acp-bridge-mcp](https://github.com/Mr-Process/acp-bridge-mcp) | MCP ↔ ACP bridge, a Worker that speaks Agent Commerce Protocol (ERC-8183). |
| [agent-decision-log](https://github.com/Mr-Process/agent-decision-log) | An audit trail for agent decisions and tool calls, on Durable Objects. |
| [mcp-validator](https://github.com/Mr-Process/mcp-validator) | Schema testing and security fuzzing for any MCP server. |
| [novaterra-edge-workspace](https://github.com/Mr-Process/novaterra-edge-workspace) | Edge workspace on Cloudflare Pages with Functions, D1, R2 and KV. |

## Agent and LLM tooling

| Project | What it does |
| --- | --- |
| [asi-pathways](https://github.com/Mr-Process/asi-pathways) | Four local experiments against Ollama: scaling, rule shifts, multi-agent coordination and self-improvement. |
| [lra-hermes-plugin](https://github.com/Mr-Process/lra-hermes-plugin) | A Hermes plugin that hands a long coding task to a Long-Running Agent and reports back. |
| [autonomous-venture-framework](https://github.com/Mr-Process/autonomous-venture-framework) | A local-first plan-then-execute agent runtime: FastAPI, LangGraph and a Next.js console. |
| [secp-ai](https://github.com/Mr-Process/secp-ai) | Pure-Python secp256k1 precomputation helpers for agents — zero native dependencies. |

Local models stay local (Ollama, MLX) until the work needs the edge.

## Firmware and embedded

PlatformIO work on ESP32 boards — a touch interface, a Cardputer build and an M5NanoC6 radio bridge. They run on my bench and are not public repos yet.

## How I work

- One repo per idea. Small, tested, and written down.
- Start from a working skeleton, not a blank folder.
- Local models by default. Cloudflare Workers when the job lives at the edge.
- Plain sentences. Every claim backed by a file, a test, or a page.
- Say what it does in the first line.

## Get in touch

- Site — [novaterra-ventures.tech](https://novaterra-ventures.tech)
- GitHub — [github.com/Mr-Process](https://github.com/Mr-Process)

---

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img src="assets/logo.svg" alt="" width="22" height="22" align="left">
  </picture>
  <sub>NovaTerra Ventures LLC · Houston, Texas · <a href="LICENSE">MIT License</a> · v0.1.0</sub>
</p>

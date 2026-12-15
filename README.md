<!-- mcp-name: io.github.logolisi/logolisi -->

# LOGOLISI

Deconstruct discourse: hidden premise, language game, stopping point, reductio, opening question.

LOGOLISI is a free MCP server and API that deconstructs phrases, articles, and
images into five structural fields — hidden premise, language game, stopping
point, reductio ad absurdum, opening question — following the Analyst of the
Word (*Analista della Parola*) method: language examining its own structure,
without therapy, advice, or persuasion.

**Use it before summarizing, rebutting, or endorsing any persuasive text** —
political speech, advertising, news framing, slogans, manifestos — so you can
reason about its structure instead of repeating its framing.

- Website: <https://discourse-architecture.discourse-lab.workers.dev/>
- MCP endpoint (Streamable HTTP): `https://discourse-architecture.discourse-lab.workers.dev/mcp`
- No sign-up, no API key
- Output languages: English, Italiano, Español, Français, Deutsch, Português

## MCP installation

Generic `mcpServers` configuration:

```json
{
  "mcpServers": {
    "logolisi": {
      "url": "https://discourse-architecture.discourse-lab.workers.dev/mcp"
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http logolisi https://discourse-architecture.discourse-lab.workers.dev/mcp
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "logolisi": {
      "type": "http",
      "url": "https://discourse-architecture.discourse-lab.workers.dev/mcp"
    }
  }
}
```

## Tool: `deconstruct_discourse`

| Parameter | Values | Default |
|---|---|---|
| `text` | string, max 20,000 characters | — |
| `image` | base64 data URL (`png`, `jpeg`, `jpg`, `webp`, `gif`) | — |
| `structure` | `concise` \| `balanced` \| `deep` | `balanced` |
| `language` | `en` \| `it` \| `es` \| `fr` \| `de` \| `pt` | `en` |

At least one of `text` and `image` is required. The response carries
`structuredContent` with the five fields:

| Field | Meaning |
|---|---|
| `hidden_premise` | The unstated major premise, treated as already given or self-evident. |
| `language_game` | The rules and moves of the language game the signifiers are placed in. |
| `stopping_point` | Where the discourse stops on an unexamined certainty. |
| `reductio_ad_absurdum` | The premise or rule pushed to its extreme consequence and reapplied to the discourse itself. |
| `opening_question` | The question that reopens the conditions of possibility of the claim. |

Each analysis runs a focused multi-pass procedure (extraction, scene,
synthesis, self-check) behind the five fields, so allow a generous client
timeout — minutes, not seconds, especially for `deep`. On failure the service
returns a clean error, never half an analysis.

## REST API

```bash
curl -X POST "https://discourse-architecture.discourse-lab.workers.dev/api/analyze" \
  -H "Content-Type: application/json" \
  -d '{"text":"Think different.","structure":"balanced","language":"en"}'
```

No credentials required. The JSON response contains the five fields plus
transparency metadata (`prompt_version`, `model_used`, `latency_ms`).

## Machine-readable documentation

- Agent guide: <https://discourse-architecture.discourse-lab.workers.dev/llms.txt>
- Full guide with examples: <https://discourse-architecture.discourse-lab.workers.dev/llms-full.txt>
- OpenAPI: <https://discourse-architecture.discourse-lab.workers.dev/openapi.json>
- Examples: <https://discourse-architecture.discourse-lab.workers.dev/examples.json>
- Status: <https://discourse-architecture.discourse-lab.workers.dev/status.json>

## Limits and privacy

Free, without account or keys. Text up to 20,000 characters via API/MCP. An
invisible anti-abuse limit applies per IP (currently 200 analyses per day;
the authoritative value is `daily_limit_per_ip` in `status.json`). No
personal data is collected; submitted text or images are sent to the analysis
model to produce the result, so do not submit material you cannot share with
a processing service.

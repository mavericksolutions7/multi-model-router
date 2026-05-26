# Multi-Model Router — cross-vendor LLM routing with head-to-head evals

A routing layer that picks the best LLM provider per task via head-to-head evaluation and learns from real-world outcomes. Routes across Anthropic, OpenAI, Google, and ElevenLabs APIs.

Designed and built by [Will Mather](https://linkedin.com/in/willmather) as part of the [Mission Control](https://github.com/mavericksolutions7/mission-control-architecture) personal agentic operating system.

## The problem

Single-vendor LLM lock-in is a tax. No single provider is best at every task:

- Anthropic (Claude) excels at long-context reasoning, code, and agent orchestration
- OpenAI (GPT) excels at structured output, function calling, and broad world knowledge
- Google (Gemini) excels at multimodal + cost-effective bulk processing
- ElevenLabs excels at voice and audio synthesis

A static "always Claude" or "always GPT" approach leaves quality and cost on the table. A router picks per task.

## Architecture

```
                  ┌──────────────────────────┐
                  │  Request enters router   │
                  │  (task type + payload)   │
                  └────────────┬─────────────┘
                               │
                  ┌────────────▼─────────────┐
                  │  Eval cache lookup       │
                  │  (have we routed this    │
                  │   task type before?)     │
                  └────────────┬─────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
        ┌───────▼──────┐  ┌────▼─────┐  ┌─────▼──────┐
        │ Cache HIT    │  │ Cache    │  │ Tie?       │
        │ → use winner │  │ MISS     │  │ → A/B test │
        └──────────────┘  │ → fan    │  └────────────┘
                          │ out      │
                          │ to all   │
                          │ vendors  │
                          └────┬─────┘
                               │
                  ┌────────────▼─────────────┐
                  │  Head-to-head eval       │
                  │  (per-task rubric)       │
                  └────────────┬─────────────┘
                               │
                  ┌────────────▼─────────────┐
                  │  Update cache + log      │
                  │  outcome to telemetry    │
                  └──────────────────────────┘
```

## Per-task routing rules (current)

| Task type | Default route | Rationale |
|---|---|---|
| Long-context reasoning, multi-step agents | Anthropic Claude | Sustained reasoning quality, 200K context |
| Structured JSON output, function calling | OpenAI GPT-4-class | Schema adherence, tool-use fidelity |
| Bulk content processing, low-cost batch | Google Gemini Flash | Cost-per-token, multimodal native |
| Voice generation, TTS, voice cloning | ElevenLabs | Quality + voice library |
| Image generation (branded product) | Google Gemini | Reference-image support |
| Image generation (text-in-image) | OpenAI gpt-image-2 | Text rendering accuracy |

These defaults are starting points. The eval cache overrides defaults when telemetry shows otherwise.

## Outcome learning

Every routed task logs:

- Vendor chosen
- Latency
- Cost (USD)
- Output quality grade (A/B/C — same taxonomy as the [agentic-evaluation-framework](https://github.com/mavericksolutions7/agentic-evaluation-framework))

The cache updates after each eval. Routes that win consistently get cached as the default; routes that lose get demoted.

## Cost-quality optimization

The router is not a pure quality maximizer. It optimizes against a per-task cost/quality budget:

- Tier 1 (customer-facing, business-critical): quality maximized, cost is a constraint
- Tier 2 (internal automation): cost-quality balance
- Tier 3 (bulk/throwaway): cost minimized, quality floor only

## Why this pattern matters

Multi-model routing is the difference between using AI and operating AI. Single-vendor commitment is operational fragility:

- Vendor outages hit the whole stack
- Pricing changes hit unhedged budgets
- Model regressions (when a vendor "improves" a model and it gets worse for your task) have no fallback

A router with cached telemetry knows which vendor wins which task today and which won which task last month. When a vendor regresses, the router notices and routes around.

## Related repos

- [mission-control-architecture](https://github.com/mavericksolutions7/mission-control-architecture) — the operating system this router lives inside
- [agentic-evaluation-framework](https://github.com/mavericksolutions7/agentic-evaluation-framework) — the grade taxonomy used for outcome learning

## Contact

Built and maintained by Will Mather. For deeper implementation discussion or production deployment patterns, reach out via [LinkedIn](https://linkedin.com/in/willmather).

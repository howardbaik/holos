# Holos v0 — Triage Router Skeleton

> Design plan saved 2026-05-31. Research/educational tool — **not for clinical use**.

## Context

Holos aims to bring multiple specialist medical AI models under one roof. The
emerging, validated pattern for this (Route-and-Execute, arXiv:2508.16839; MAM;
MedRoute; NVIDIA MONAI Multimodal) is **triage → route → specialist executes**:
a medical LLM reads the input, matches it against structured *model cards*, and
dispatches to the right downstream model.

This plan builds the **v0 skeleton**: the routing engine and dispatch framework,
with **stub** specialist adapters and a **local MedGemma** triage step. No heavy
specialist model is integrated yet — the goal is a clean, working orchestration
core that real models plug into.

Decisions locked:
- **UI:** Shiny for Python.
- **Scope:** router skeleton only — stub adapters, defer real model integration.
- **Inference:** local-only.
- **MedGemma role:** router only (classifies modality/intent + dispatches; it
  does not itself answer in v0).

## Approach

A small Python package with three decoupled layers:

1. **Input layer (Shiny UI)** — text box + file upload (2D image in v0). Captures
   a typed `TriageInput` (modality + payload). Designed so echo-cine and CT-series
   modalities can be added later without reworking the UI contract.
2. **Triage engine** — pluggable. A zero-dependency rule-based engine is the
   default so the app runs out of the box; a MedGemma engine (local, optional)
   is selected via config. Both implement one `TriageEngine` protocol and return
   a `RoutingDecision` (chosen model card + justification + confidence).
3. **Adapters** — one per specialist domain, all implementing `BaseAdapter`. In
   v0 these are stubs that return a canned `AdapterResult` plus the model card,
   so the full path (input → triage → dispatch → result) works end to end.

The router matches against a **model-card registry** (Route-and-Execute style):
each card declares domain, supported modalities, capabilities, input format, and
`status` (`stub` / `available`). The triage engine picks the best-matching card;
below a confidence threshold it falls back to an "unsupported / needs human"
result rather than guessing — important for the medical framing.

### Proposed layout

```
holos/
  pyproject.toml                # package + deps (shiny; transformers optional extra)
  README.md                     # update: architecture + research-use disclaimer
  src/holos/
    app.py                      # Shiny UI + server: input -> router -> result
    config.py                   # env-driven: which triage engine, model id/path
    schemas.py                  # Modality enum, TriageInput, RoutingDecision, AdapterResult, ModelCard
    registry.py                 # model-card definitions + adapter lookup
    router.py                   # ties triage engine + registry + threshold fallback
    triage/
      base.py                   # TriageEngine protocol
      rules.py                  # RuleBasedTriage (default, no heavy deps)
      medgemma.py               # MedGemmaTriage (transformers, local, optional)
    adapters/
      base.py                   # BaseAdapter: model_card, supports(modality), predict()
      general.py                # general medical Q&A stub
      echo.py                   # EchoAdapter — PanEcho target (stub)
      ct.py                     # CTAdapter — Merlin/TotalSegmentator target (stub)
  tests/
    test_router.py              # sample inputs -> expected routing decisions
```

### Key design points

- **Triage engine is swappable** (`TriageEngine` protocol). Default
  `RuleBasedTriage` (keyword + file-type matching) means `shiny run` works with
  zero model download. `MEDGEMMA` config flag switches to `MedGemmaTriage`.
- **MedGemma locally on Apple Silicon:** load `google/medgemma-4b-it` via
  `transformers` with the MPS device (gated model — needs HF login). The triage
  prompt lists the registry's model cards and asks for `{card, confidence,
  justification}` as JSON. Keep this isolated in `triage/medgemma.py` behind the
  protocol so the rest of the app never imports transformers.
- **Adapter interface mirrors real model I/O** so future integration is a drop-in:
  - `echo.py` → **PanEcho** (Yale CarDS, open) — input: echo cine/DICOM video.
  - `ct.py` → **Merlin** (Stanford, open, 3D CT-VLM) and/or **TotalSegmentator**
    — input: 3D CT volume (NIfTI / DICOM series).
  - `general.py` → text / 2D image.
  Each stub returns its `ModelCard` + a placeholder result; `status="stub"` is
  shown in the UI so it's never mistaken for a real prediction.
- **Modality typing now, even with only text+image wired** — the `Modality` enum
  includes `ECHO_VIDEO` and `CT_SERIES` so the registry and router are already
  shaped for the heavy models; the UI just doesn't expose those uploaders yet.

## Reuse / references (for later phases)

| Domain | Model | Source |
|---|---|---|
| Echocardiography | PanEcho (view-agnostic, multi-task, open) | https://www.cards-lab.org/panecho |
| Echocardiography | EchoNet-Dynamic / EchoJEPA | Stanford / arXiv:2602.02603 |
| Abdominal CT | Merlin (3D CT vision-language FM) | https://www.nature.com/articles/s41586-026-10181-8 |
| Abdominal CT | TotalSegmentator (100+ structures) | https://pubs.rsna.org/doi/full/10.1148/ryai.230024 |
| Triage LLM | MedGemma | https://developers.google.com/health-ai-developer-foundations/medgemma |
| Router pattern | Route-and-Execute (model-card matching) | https://arxiv.org/pdf/2508.16839 |
| Multi-agent ref | MAM / MedRoute / MONAI Multimodal | arXiv:2506.19835; NVIDIA |

## Verification

1. Install: `uv pip install -e .` (or `pip install -e .`) in the repo root.
2. Run the app: `shiny run src/holos/app.py` → open the served URL.
3. Manual end-to-end checks (rule-based engine, default):
   - Cardiology question (e.g. "estimate ejection fraction from this echo")
     → routes to **Echo (PanEcho)** adapter, shows stub result + `status: stub`.
   - Abdominal-CT question → routes to **CT (Merlin/TotalSegmentator)**.
   - Generic question → routes to **General**.
   - Off-domain / ambiguous → **unsupported / needs human** fallback.
4. Automated: `pytest tests/test_router.py` — asserts routing decisions for the
   sample inputs above, including the below-threshold fallback.
5. (Optional) Set the MedGemma flag + HF auth and confirm `MedGemmaTriage` loads
   and returns a parseable routing decision for one text input.

## Out of scope for v0 (explicitly deferred)

- Real specialist model weights/inference (PanEcho, Merlin, TotalSegmentator).
- Echo-video and CT-series uploaders + DICOM/NIfTI preprocessing.
- Hosted/remote inference, auth, multi-user, persistence.

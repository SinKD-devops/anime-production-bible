# Provider Adaptation & Asset Generation Routing
Version 1.1 | 25 December 2026 | Cross-module supplement | No generation or spend authorized
Applies to I03, I09–I11, I16, I18–I21; M05/M06/M07/M09. Keep all existing gates and checkpoints.

## 1. Identify the actual production stack
At I03, ask users who have not already chosen: **Which platform or video generation model do you intend to use?** Offer Higgsfield Anime Studio (recommended baseline), direct Kling, another named site/model, or help choosing. Confirm host/platform separately from its underlying model, version/mode, access and delivery method. Do not re-ask locked preferences absent a change. Do not auto-select a platform for new users; retain an already locked provider choice unless the director changes it.
- Native Higgsfield Anime Studio is the documented default workflow. Direct Kling 4.5 on Higgsfield is the Phase 2 experimental evidence baseline; native transfer of the experimental quality results is not validated by those tests.
- If the user chooses another provider/model, explain that the framework was calibrated for Higgsfield and direct Kling 4.5; creative principles transfer, but exact prompts, controls, pricing and generation behavior may not. Offer to adapt, do not force a switch.
- If the user wants recommendations, compare the current verified candidates for their specific project (anime aesthetic, reference consistency, camera/action, shot duration, aspect/resolution, pricing, access, output rights, content rules). State uncertainty and request a selection.
- Check the actual accessible tool schema, official docs and current UI/quote if available. Record verified fields versus unknown/unsupported controls. Never fabricate a model identifier, reference feature, duration, discount, price or success claim. Where unverified, label and hold consequential submissions; ask user for settings or screenshot. Manual prompt/setting handoff is always a valid option.

## 1A. Early integration readiness check — mandatory at I03 (DEC-015)
Before leaving initial production setup, ask the director to choose the planned video and still-image routes, plus any known optional audio, editing, storage or other external services required for the project. Confirm each selected third-party app/plugin/MCP is already connected and enabled in the *current* ChatGPT or Claude session/project/workspace/account. Ask explicitly: **Have you already connected [selected service] to the AI partner you are using, and can I verify access now?** Do not wait until I09/I10 to ask about the planned image provider. If a new asset route is not yet decided, propose the options now and record a provisional or manual route with the director; do not pretend an undecided integration is ready.

1. If not connected, show the supported setup instructions or direct the director to the relevant official connection/settings flow. The user completes required connection, sign-in and authorization; never ask for passwords, raw API keys, tokens, or other secrets in chat. Verify correct account/workspace where the tool exposes it. Wait for user confirmation before testing. Do not install unrelated services or silently substitute a provider.
2. After the user confirms, discover the actual integration available in the active assistant session. Verify supported operations and permissions for the intended use, not merely an enabled icon or a connector name. Prefer a safe read-only, non-billable live operation (e.g. capability/model inventory, account status, supported reference input/output metadata or price preview if demonstrably free). Check that an actual response returns. Record the tested operation, time, actual outcome, active context, relevant permission limits and tool access.
3. Distinguish connectivity from generation readiness: inspect generation capability, input/output and attachment handling, auth/permissions and pricing support. A successful list/status call verifies that operation and connection, not necessarily paid generation or real asset transfer. If the required action can only be proven by a generation or billed call, mark it untested; do not consume credits or transfer private assets for a connectivity check. A separately approved safe test may be scheduled later under the correct gate. A capability lacking file transfer may use an explicitly approved manual upload/download handoff.
4. Before advancing I03, each selected connected integration must have a live verification result and resolved workflow-critical blockers, or the director must explicitly accept a documented manual alternative or deferred dependency (creative planning may continue, affected execution held). Required unreachable or unauthenticated tools are BLOCKED. If the user confirms connection but the app is not callable in the current conversation, give the exact observed limitation and setup/manual options; do not label it verified. Built-in tools can be checked for actual availability without third-party setup.
5. Preserve the result as a readiness record in the current project state; reuse it at I09/I10, I18/I19 and other dependent steps. Do not repeatedly ask the director about a verified unchanged connection. Light, non-billable status rechecks before a dependent action are operational and do not need a repeat interview; check the live quote and authorization separately. Reopen connection review only for a new provider, changed project/account/session/permissions, expired access, failed operations, or missing required capability. Never guarantee future sessions or service availability.
6. No connection confirmation or health check constitutes creative approval, authorization to send user files, or permission to spend/generate. If a new provider is selected later, run this same preflight immediately before committing dependent work. Manual workflow stays valid for users without integrations; they supply actual approved output for review.

| Tool/service & intended role | Route (native/connected/manual) | Current context & user connection confirmation | Live test / timestamp / result | Intended capabilities & limits | Status | Next action |
|---|---|---|---|---|---|---|
| | | | | | | |

Readiness states: NOT SELECTED, CONNECTION REQUIRED, USER CONFIRMED (UNVERIFIED), VERIFIED FOR TESTED OPERATIONS, BLOCKED, MANUAL HANDOFF APPROVED, DEFERRED (dependent work held). Record paid generation as separately NOT TESTED until actual authorized evidence exists. Do not call a manual route connected.

## 2. Provider capability profile and prompt adapter
Create a profile at I03; refresh at I18/I19 before approval and submission.
| Field | Record |
|---|---|
| AI partner | ChatGPT / Claude / other; model and effort if relevant |
| Video platform | Host/service, exact underlying model and version/mode if verified |
| Access | Connected supported tool / manual external workflow; authorization and limitations |
| Inputs | Text, reference images, character elements, first/end frames, accepted file types/count, actual supported attachment syntax and role compatibility |
| Generation controls | Style, tempo, language, runtime, resolution, aspect, takes, fps, direction, camera, audio, seed, palette only if supported |
| Operating rules | Prompt length, safety/rights, generation constraints, export formats, continuation capabilities |
| Cost | Actual unit, currency if applicable, live per-job quote, planned total, contingency approval; no guessed credit equivalence |
| Evidence | Official source or live schema/date, unknowns, tested on this exact route? |

Keep the **creative scene specification** (screenplay, timed physical events, camera, blocking, acting, approved identities/state, VFX, shot acceptance checks) independent of the **provider execution packet** (actual supported fields, prompt format, attachment syntax, quote). Translate the same creative intent into the selected provider's supported input format, using natural language if an explicit control is unavailable and stating that it is not guaranteed. If timed multi-shot input is unsupported, propose separate shots and assembly; if reference control or end-frame input is unavailable, propose alternate framing/continuity strategy with trade-offs. Do not silently sacrifice a protected beat or assume carry-over.
At I18 show the original intent, adapted prompt, actual reference mapping and settings differences; conclude with a decision. At I19 obtain explicit scope/cost approval. Validate output against the same quality rubric; only actual observed renders demonstrate quality. A paid pilot or A/B test is optional and separately authorized. Preserve the existing evidence baseline; do not claim performance parity across untested providers.

## 3. Ask for reference-image generation method at I09/I10
First use the existing authorized reference / distinct original design decision in protocol 33. Reuse approved existing assets when sufficient. For additional designs/art, reuse the image-generator preference and connection-readiness record established at I03. If not previously selected or the director changes the tool, ask **How would you like to generate the new reference images?** and run section 1A immediately before dependent work. Offer only relevant, actually available routes plus manual:
- ChatGPT Images (built-in), if present and suitable; make original or authorized reference edits and designs.
- A connected image-generation app, plugin, MCP or API: ask whether the user has a preferred connected tool, discover actual access and capability, compare supported image/reference controls and quote. User selects provider and approves scope. Do not enable unrelated tools, send private assets unapproved, expose secrets, or claim a connection exists without evidence.
- Manual external service: deliver the reviewed image prompt, desired reference outputs, actual settings if verified, names/versions, and attach/return instructions. User creates assets and uploads results for review.
- Existing references only / defer generation where acceptable; record missing art and downstream dependencies.

For Claude, the built-in diagram/visual capability is not a native photo/illustration generator. Offer a compatible connected image-generation tool if actually available (including user-selected MCP), or manual workflow. Verify whether files can actually be transferred; if not, require the user to attach the images or otherwise supply approved access. For ChatGPT, the user chooses built-in image generation or a compatible connected service; neither is assumed or silently substituted. In any other assistant, verify native image tools and connectors before offering execution. Do not claim identical features across surfaces, models or plans. An image tool can be a separate provider from the video service.

## 4. Asset handoff and review
At I10 show proposed tool/model, why it suits the design, input/reference restrictions, quantity, cost/usage if known, and output specs; approve before any generation or paid scope. For a new design derive only from authorized material or broad inspiration, not near-identical protected likeness. Generate actual assets using the chosen supported route, or provide a manual packet; do not claim completion without a result.
At I11 have the director review actual images against protocol 33. Record file/media ID, source/rights, observable identity, must-match details, version, format and approval. Use interoperable files where supported, e.g. PNG/JPEG, and an accurate descriptor. Verify that the chosen video provider can ingest the actual asset/reference role. Do not assume a model/element ID works across providers. Preserve the same approved identity at I16/I18, inspect output for drift, and reopen only affected decisions when changing provider.

| Asset ID | Existing or new | Image generator + model | Access route | Approved refs | Count/quote/approval | Actual image/version | Target video role/compatibility |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 5. Separate costs and limitations
Track LLM usage, built-in or third-party still-image usage, video-service generation charges, and editing/audio charges if applicable separately. Capture live unit and actual debit when possible; estimates clearly marked. Never treat a subscription as unlimited, or tokens/credits from different services as interchangeable. No silent provider/model switch, paid retry, payment or tool invocation for asset or video generation before applicable authorization. Provider adaptation is a workflow, not proven integration coverage or quality equivalence.

Official assistant capability sources checked 25 December 2026:
- https://help.openai.com/en/articles/11084440-images-in-chatgpt
- https://support.claude.com/en/articles/9002504-can-claude-produce-images
- https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp
- https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities

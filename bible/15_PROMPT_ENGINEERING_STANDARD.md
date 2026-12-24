# M05 — Prompt Engineering & Platform Preflight
Version 1.4 | 25 December 2026 | Studio standard 1.9
Owner: Production, reviewed by Story/Art | G3/G5 | Native Anime Studio recommended baseline; verified alternate routes permitted

## Route selection (verified 23 December 2026)
Native Anime Studio is the recommended baseline. At I03 choose and document one verified route per film. Apply [protocol 34](34_PROVIDER_AND_ASSET_GENERATION_ROUTING.md) for alternative providers and connection readiness; the tables below are Higgsfield-only examples, not universal settings. Preserve approved creative direction and inspect actual output rather than assuming the model will implement every instruction.

| Control | Direct Kling workflow | Native Anime Studio workflow |
|---|---|---|
| Model | kling_4_5_preview | animation_studio_video |
| Source | 3–45 whole seconds; 480p with draft:true for our preferred economical resolution | 3–45 seconds; 480p default, or 1080p if approved |
| References | Use one prepared authorized sheet as start_image (trim afterwards) OR one actual first frame (no sheet trim) OR text alone; route specifically leaves end_image and image_references out even though catalog supports other combinations | Up to 10 image_references named @image1… in attachment order OR start_image + optional end_image OR text; never mix refs and frame roles |
| Directing | prompt_mode:director; author exact timed staging | Scene prompt with native reference map; no REFERENCE SHEET block, opens on action |
| Style | Approved look via prompt and references, permitted effects only | Live style/palette controls, omit conflicting palette; direction fight/romance/family/thriller if appropriate; tempo unset with numbered shot ranges |
| Drawing rate/audio | Raw 24 fps per recipe, qualitative drawing cadence; supported finish processing for lower rate/mute | fps 8/12/16/24; sound:false if deliberately muted, language ja/en |
| Finishing | Preserve raw and finished; trim actual sheet frames with matched audio; inspect and verify clean trimmed clip | No manually drawn sheet/Takes workflow or finish.py as ordinary native trim; inspect finished media and only edit actual defect if needed |

Current provider documentation and model controls take precedence over this planning snapshot. Confirm actual inputs, permissions, supported settings and quote before generation. No paid pilot without approval. Follow the collaborative reviews until the director explicitly authorizes the scope.

## User-facing configuration and prompt review (Collaborative Co-Director standard)
Default to Collaborative Co-Director Mode and hold for actual user decisions at applicable I01–I23 reviews. At I03 present a recommended project configuration as an editable setup panel when the surface supports one, or a compact table and plain-language override choices otherwise. Explain alternate settings, creative and technical trade-offs, and debate the best choices until the user confirms the revision. At I18 show each complete scene prompt and settings, present alternatives or improvements for meaningful direction choices, and review them with the user; do not finalize prompts or lock creative decisions silently. Use the current selected model/schema/recipe to validate controls, options and input compatibility; do not invent style IDs, Auto values, costs or possible parameter combinations. Present model, approved style/visual anchor, tempo treatment, scene direction, dialogue language, aspect, resolution, source durations, drawing rate, sound, takes, palette/reference lock and payment mode. Typical proposed values are native Anime Studio, 480p, 16:9, 24 fps for action, one variant and Auto/unset tempo with numbered shot ranges. All other values depend on the brief and verified options. For language use the verified supported values and explicitly select the approved dialogue language if necessary. Use compatible art choices for the same aesthetic.

Record configuration ID/revision and approved defaults; scene packets identify overrides plus reasons. Revalidate the selected configuration against reference-input or exact start/end-frame workflow (never mix roles; check actual supported aspect), exact runtime/quantity and live price before submission. A review button or setting selection is not a payment authorization or a persistent account change. Show quote, approved budget/scope and protected creative choices together at the relevant existing gate. Do not repeat unchanged approved questions. Interact on each new meaningful creative/technical development or scene override, including prompt improvements and trade-offs; wait for approval or explicit delegation before advancing. Reopen affected locked decisions if they change. Scope or credits beyond approval, or a required input/policy blocker, require resolution before submission. A simulation is plan-only with no project mutation or generation.

## Prompt compiler checklist
1. Resolve exact screenplay, storyboard, visual bible, asset revisions, blocking map, current state, genre/style, source length and route. Freeze mandatory details and protected beats. No missing/contradictory variants, camera direction or unauthorized source.
2. Create draft from structured packet. Write what is actually visible/audible within each shot, one camera and one dominant event, causal result, cut cue. Keep active shots substantive. Wardrobe/anatomy/location fixed, use approved state changes. Avoid negative list overload.
3. Check the selected model’s current instruction limits and required formatting. Prioritize the timed shots, approved references, essential continuity and dialogue. Remove repeated adjectives first, and split overly complex material at a motivated boundary only with approval.
4. Declare continuity editing, shot range from 0 to source seconds with no gaps, spoken line attached to actual speaker in relevant shot, pauses and cue timing. Fit approved scene language. Music absent in direct Kling scene prompt according to recipe; score separately if authorized. Keep one style and appropriate contrast, no prohibited effects or gratuitous flash.
5. Attach verified media exactly as approved. For a direct sheet route describe what panels show and hard-cut to moving full-frame film; for a real first frame begin motion directly and do not cut away that opening; native @image mapping only when using native refs. Model schema for independent standalone requests may permit other input roles; use only confirmed compatible supported route, never mix.
6. Count characters/whitespace words; validate ranges, route-specific params, reference count/role/IDs, storyboard state, protected lines and dependencies. Use official episode compiler/check_sequence for a run where appropriate; for plan-only verify manually. Compiler checks structural details, not compliance, story quality or job state.
7. Record exact prompt, model/settings, attachment IDs/order, digest or immutable packet revision, current exact quote, auth cap, job ID, actual outcome. Compare returned media to intended beats, not prompt quality.
8. Quote settings and quantity, not draft text alone; follow native/direct estimate-specific fields and current recipe; price-only success is no readiness or safety guarantee. Include costs of paid sheet prep and later finalization separately. M07 controls authorization, statuses and retries.

## Copyable framework — native Anime Studio (default)
[Duration]-second original [approved genre and scene purpose]. Begin on moving full-frame action.
REFERENCES. [For attached references only, map @image1, @image2, etc. to approved identities, locations and props. Omit for the start-frame workflow.]
CHARACTERS AND LOOK. [Locked identity, costume, props, visual style, lighting, atmosphere.]
SHOTS.
1 (0–Xs) [Framing, camera, character movement, acting, causal action and cut cue.]
2 (Xs–Ys) [Continuation, motivated cut, verified screen direction, consequence and signature payoff.]
SOUND AND DIALOGUE. [Exact approved words, speaker, timing, original voice/foley or no sound as appropriate.]
CONTINUITY. [Opening state, changes, protected ending pose, location and screen direction for next clip.]
Use the approved reference-input or frame-input workflow, never mix them; omit any manual reference-sheet opening/trim instruction. Keep exact consecutive shot timings and follow live native style, tempo, language and supported prompt limits. Adapt durations per scene. Inspect the final render for beat, identity and join fidelity. Never submit placeholders.

## Copyable framework — direct Kling with prepared sheet (exception)
SOUND. Original voices and scene foley only; exact silence/ambience cue.
REFERENCE SHEET. State actual panel appearance and location/identity; sheet is not film. Silent short reference opening then hard cut into full-frame film, no reappearance.
[Duration]-second original hand-drawn [scene function]. [One sentence goal].
CHARACTERS. [Approved identities, features, costumes, props, voices].
EDITING. [Exact N shots, screen direction, continuity, light throughout, hard cuts].
LOOK. [Approved medium, palette, drawing movement, permitted effects and essential constraints].
SHOTS.
1 (0–Xs) [First film shot instruction per live direction guide. Subject, camera, action, result, cut].
2 (Xs–Ys) [Continuation, etc.; exact lines in corresponding shot].
TALK. [Language and exact speaker/lines/pause, or no speech].
For real first frame: omit sheet and follow one-shot or multi-shot direction with actual first-frame behavior. For native replace sheet block with REFERENCES. @imageN... and use native prompt structure. This framework is not an executable request; never submit placeholder tokens.

## Fidelity and provider adaptation
Use [protocol 33](33_VISUAL_FIDELITY_AND_REFERENCE_INTELLIGENCE.md) to preserve protected visual attributes via genuine compliant creative treatments and to bind approved actual image/version and accurate descriptor. Use [protocol 34](34_PROVIDER_AND_ASSET_GENERATION_ROUTING.md) to translate the provider-neutral creative scene specification into the chosen provider execution packet, with supported settings and references only. Never disguise prohibited material or copy a distinctive protected likeness without authorization. Verify actual prompt, roles, quote, user approval and limitations; no invented tool or settings.

## Content and rights gate
Record authorized source provenance and permitted usage, identity/likeness/voice consent as appropriate, age and audience, fictional non-graphic action plan, review of input and output, provider Terms and Trust guidance, and exact status. Do not generate specific protected content without appropriate rights; prior success is no evidence of authorization. If rejected, record job ID/time/model/route/exact prompt/inputs (private)/status and actual credit debit/refund. No guess of safety cause, disguised resubmission or model switching to bypass moderation. If likely incorrect, use official Trust review route and include relevant context. Material creative change that complies with policy must be reviewed and approved in scope before submission; no unchanged retry.

| Packet / route / settings digest | Source & variant lock | Prompt count | Roles and timing valid | Compliance / rights | Quote & approval | Status/job |
|---|---|---|---|---|---|---|
| | | | | | | |


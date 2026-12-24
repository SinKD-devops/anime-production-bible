# Scene Packet — Handoff & Generation Template
Version: 0.7 | Owner: Production; reviewed by Story & Art | Status: TEMPLATE

Duplicate per scene. Each packet is self-contained and versioned. Use 09_ANIME_DIRECTING_AND_QUALITY_STANDARD.md v2.2 and M01–M14 for creative acceptance. Mark non-applicable fields with a rationale, not a fictional pass.

## Header
Packet ID / scene ID:
Script version:
Visual Bible version / art anchor ID:
Approved sheet/asset IDs and versions:
Continuity state IDs:
Film time range / intended finished seconds / source duration / exact-tolerance:
Project configuration ID / approved revision / scene overrides and rationale / approval or in-scope decision:
Selected verified provider / model route / model ID / verified aspect, resolution, style, tempo, scene direction, drawing rate, language, palette/reference lock, sound, payment mode:
Storyboard / key-pose preview ID+version, or rationale/accepted exception for complex shot:
Scene tier (hero/core/support), complexity (low/medium/high):
Modules involved / protected hero dimensions and acceptance tests:
Recipe/model schema verification date:
Dependency graph after IDs / required observed exit or approval / ready status:
Gate and director approval reference:
Authorized source seconds and take count / exact quote and credit limit / prior scoped approval reference:
Setup review or approval state (proposed / reviewed / scoped spend authorized); never confuse a selected setting with generation permission:
Live quote / payment entitlements / cumulative budget + pending exposure:
Prompt version / char and word count / validated input roles and order:
Rights provenance and content preflight; exact status/incident if rejected:
Provider capability profile / readiness evidence / limitations (protocol 34):
Protected visual attributes / actual compliant changes / user approval (protocol 33):
Creative scene specification / translated provider execution packet / differences:
Actual reference ID/version / attachment role / accurate matching description / current state:
Hybrid routing only if escalated (protocol 35):

## Collaborative co-direction review (Collaborative Co-Director standard)
For I12–I18 and subsequent take/assembly review I20–I22, present the relevant concrete scene plan and alternatives to the user. Explain recommendation, trade-offs and constructive critique (readability, force, pacing, facial acting, visual impact, continuity, feasibility, cost). Debate/revise until approved; note explicit delegation only if given. Preserve already approved unaffected canon and do not silently lock new creative decisions.
| Checkpoint | Draft / alternatives / recommendation | Trade-offs / feedback and revision | User decision / version / explicit delegation | Approved or waiting |
|---|---|---|---|---|
| I12 Storyboard | | | | |
| I13 Choreography / ensemble | | | | |
| I14 Cinematography / animation / acting | | | | |
| I15 VFX / lighting / environment | | | | |
| I16 Continuity / joins | | | | |
| I17 Sound | | | | |
| I18 Exact prompt / settings | | | | |
| I20 Take comparison / choice | | | | |
| I21 Assembly / joins / revisions | | | | |
| I22 Post-production | | | | |

A creative review is separate from approval of paid work. Show the exact scoped quote and approval at I19/G3 before render submission. A pending decision blocks only dependent work; actual chosen take and any observed exit must be verified before dependent clips/edits.

## Handoff payload
1. Story: scene goal, audience takeaway, context, reveal restrictions, world rules and character motivation.
2. Art: exact panel-to-asset mapping; immutable designs, appearance, palette, materials, setting and lighting. Label per-panel use.
3. Production: stage layout, opening composition, actor positions and motion, shot timing, camera, physical effects, performance beats, sound and delivery checks.
4. Continuity: entering state, every planned state change, expected exiting state.
5. Reviews: narrative approval, visual approval, technical generation readiness, budget authorization.

## Direction and continuity preflight
Story goal / information already known; M13 genre promise, motif, protected choice and resulting knowledge:
Information or image withheld; first reveal beat:
Signature event and visible result:
Blocking map / screen axis / positions, routes and obstacle landmarks:
M10 camera style and focal composition: CIN/CAM IDs, start/end framing and motive, critical detail:
M11 performance: character objective/subtext, receive/process/commit cue, line/speaker and listener response:
M12 color script/still and lighting direction, environmental trigger → response → settled state:
M14 ensemble: cast/group depth, focus hierarchy, one main action/beat, state and focus-transfer cue (N/A if not ensemble):
Intended cadence (playback fps, hold, burst, release, afterbeat):
Critical motion: anticipation/load → contact or activation/change → resistance/buildup → release/displacement → recovery:
Which face, prop and place details must be readable; authorized variant and switch beat:
Scene-specific reference role(s), exact IDs/order, per-panel readability (design only vs motion instructions):
Light/palette baseline, effect/background contrast, deliberate change:
Dialogue/foley/silence/music cue plan and separate approvals if required:

### Timed shot plan
| Shot / local time | Framing and camera | Entry → action/change → exit, cadence | Effect / sound | Continuity and visible test |
|---|---|---|---|---|
| | | | | |

Use M01 storyboard and M02 exchange sheet for complex action, M03 technique IDs and M04 effect phases (as relevant). Validate source time ranges sum to requested length; show the signature causal action clearly before cutting. Plan geography before rapid close-ups where applicable; don't repeat unnecessary establishing shots.

### Join card (repeat per continuity-sensitive boundary)
Prior shot / next shot IDs:
Next opening pose, movement phase, direction and intent:
Prior exit pose, residual momentum, cut cue / matched action:
Identity, wardrobe, prop, environment and gaze:
Approved palette/lighting still ID + time / verified input role or offline comparison:
Audio transition, intentional discontinuity or corrective option:
Post-render actual exit/entry timecodes; motion, identity, color and audio result:
If frame-exact dependency exists, wait for the verified selected still. Independent clips use self-contained canon and deliberate cuts. Never replay an action across the join.

## Prompt assembly template
- **Reference strategy:** follow M05/M06 route-specific rules (direct Kling prepared sheet or real first-frame start_image, or text; native @image reference list or frame route). Use currently supported authorized input roles. If the route opens on a numbered sheet, use it as a design reference, then hard cut to full-frame animation. Some native routes construct/trim their own sheet. No sheet, labels, panels, borders or morphing in the film. Validate actual first film frame in edit. Do not mix disallowed reference/start/end inputs.
- **Scene goal / context:** what the viewer must understand; what must remain hidden.
- **Look:** approved drawing style, lighting, palette and locked features.
- **Input map:** Panel N → exact asset/design/location/lighting version.
- **Characters and continuity:** exact state in this scene, props, pose and any previous changes; explicit desired state at end.
- **Geography:** clear physical layout, screen positions, axis and readable transitions.
- **First composition and rhythm:** framing, visual hierarchy, action beats, holds and motion.
- **Timed shot list:** independent start/end time per shot, desired actions, camera position and movement, lighting, performance, reveal, cadence, readable action change and transitions.
- **Physical effects:** meaningful activation/buildup/release, believable environment response, contrasting readable color, follow-through and material behavior.
- **Dialogue/audio:** exact lines with emotions, production sound cues, silence when needed. Plan score and subtitles consistently in post.
- **Constraints and QC:** positive locks, forbidden drift, reveal checks, continuity and acceptance criteria.

## Advanced directing checks (Phase 1; link cards, do not overload prompt)
Use M10 to establish composition and purposeful camera movement; M11 to preserve expressive acting and line timing; M12 to preserve light/color and physical environmental change; M13 to preserve story state, genre promise and motif; M14 for high-complexity multi-character sequences. Hero checks retain M09 floors. Apply only scene-relevant cues and condense to route-specific prompt limits in M05. Complex previews are planned/authorized separately; this packet is not approval for extra art or testing.

| Shot ID | CIN/CAM and focal role | ACT performance / exact line/cue | LGT/ENV state; palette still | NAR protected beat / ENS transfer | Actual evidence & dimension |
|---|---|---|---|---|---|
| | | | | | |

## Handoff record
| Packet | Sender | Recipient | Input versions | Requested action | Deadline / dependency | Status | Acceptance / decision ID |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Readiness checks
- [ ] Self-contained (no hidden dependency on other pending takes).
- [ ] Timings and runtime validated; tool supports inputs and lengths.
- [ ] Story reveal, camera/action geography, readable signature event and cadence planned.
- [ ] Scene-relevant reference board or attachments legible; correct variant and face/prop details.
- [ ] Join cards plan next opening, momentum, palette and audio; dependencies resolved or blocked.
- [ ] Visual and sound acceptance tests defined before spend; Phase 1 creative cards or documented N/A; camera motive, character decision/reaction, read-at-size color/environment, narrative change and ensemble focus where relevant.
- [ ] Story and Art approve packet versions.
- [ ] Cost quote, take count and budget approved before submission.
- [ ] Exact route, quote, prompt limits and roles checked; no mixed frame/reference inputs.
- [ ] Hero floors, high-risk preview and exposure captured, observed dependencies resolved.
- [ ] Job IDs recorded after submission; no unverified duplicates.

## Post-generation acceptance (complete for the selected take)
| Test | Expected | Observed timecode / artifact | Result / correction |
|---|---|---|---|
| Story and protected reveals | | | |
| Face / art anchor / props | | | |
| Geography / action / cadence | | | |
| Signature effect / follow-through | | | |
| Join motion / palette | | | |
| Dialogue / audio / rhythm | | | |
| Export settings / timecoded trims | | | |

Score actual media on M09’s existing 100-point rubric and hero genre-critical floors; assess failed shots separately. Use M08 for actual editing and audio verification. Record NOT VERIFIED where observation is unavailable. Select for narrative and visuals, preserve originals, and quote any extra paid work before submission.

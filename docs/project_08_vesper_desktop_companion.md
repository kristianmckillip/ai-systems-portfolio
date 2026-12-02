# Project 08 · Vesper Desktop AI Companion & Hub

**Platform** Windows · C# · Windows Forms companion · WPF/XAML Hub

**November milestone** Everyday Hub approved for personal use on November 29, 2026

**Product lead** Kristian McKillip

This update covers November 19–29, 2026, with earlier companion work retained as historical context.

Vesper evolved from a character-driven Windows AI companion into a modular desktop application ecosystem supporting 12 application destinations and three demonstrated conversational creative workflows.

As product lead, I directed application architecture, interaction design, integration priorities, AI-assisted engineering, regression recovery, and release acceptance. AI coding agents supported implementation, debugging, and testing. I retained responsibility for product decisions and determining whether the delivered software met its requirements.

The hardest part of the November release was getting the installed applications to work together reliably. I had delegated day-to-day coordination to an AI assistant called Que. When build identity, testing, and handoffs became difficult to track, I resumed direct project management, gave Astra technical decision authority within a defined scope, and signed off on an identified build after live checks on my workstation.

## From desktop companion to launcher-first Hub

| October 9 companion | November 19–29 Hub development |
| --- | --- |
| The Windows Forms companion owned the conversation experience, animated character, memory, model routing, and speech. | A separate WPF/XAML Hub owned navigation, resource gauges, manuals, and launch transitions. Specialized applications kept their own interfaces. |
| Local LM Studio and cloud OpenRouter provided inference. Context policy governed provider access, and selected tools had scoped approvals. | The Hub gave selected Companion requests a defined handoff into image generation, music playback, or short-form song generation. |
| Historical runtime logs and source inspections established core behavior. Newer changes were evaluated in isolated candidates. | Acceptance also required checking the installed executable, the actual app window and process, an observable workflow result, and the rollback path. |

I scoped the visual work to Hub-owned surfaces. I wanted a calmer daily interface while preserving the pixel art, humor, and character animations. Classic provides a card-based launcher. Studio presents the same destinations in an illustrated room. Both layouts are part of the approved Everyday release. The route list covers Companion, Image Studio, Music, DakiCraft, DesignCraft, LightCraft, PDFCraft, PhotoCraft, EffectCraft, FilmCraft, VectorCraft, and SoundCraft. The Hub surfaces RAM, GPU, and VRAM readings. KOMA and Speech were outside the redesign scope.

Most routes open standalone applications. Image Studio also needs a service lifecycle. Its managed path identifies the Hub-owned InvokeAI engine, waits for editor readiness, and only offers shutdown for the verified, idle session it owns. The updated Hub pairs with a private Companion installation with its own settings and history. Enrollment binds the installed peers to the workflow mailbox, which carries requests and results across the application boundary.

### November logical product architecture

This diagram illustrates product responsibilities and logical handoffs. It is not a verified process-level dependency graph. Classic and Studio are alternative presentations of the same Hub; the destinations retain their own interfaces. The three labeled creative handoffs represent the demonstrated Companion workflows, not acceptance of every destination's internal functions.[^nov-workflows]

```mermaid
flowchart LR
    subgraph Hub["WPF/XAML Hub"]
        Classic["Classic presentation"] --> Launcher["Shared launcher"]
        Studio["Studio presentation"] --> Launcher
        Handoffs["Companion workflow handoffs"]
    end

    subgraph Destinations["12 application destinations"]
        Companion["Companion - Windows Forms"]
        ImageStudio["Image Studio"]
        Music["Music"]
        DakiCraft["DakiCraft"]
        DesignCraft["DesignCraft"]
        LightCraft["LightCraft"]
        PDFCraft["PDFCraft"]
        PhotoCraft["PhotoCraft"]
        EffectCraft["EffectCraft"]
        FilmCraft["FilmCraft"]
        VectorCraft["VectorCraft"]
        SoundCraft["SoundCraft"]
    end

    Launcher -->|Launch routes| Destinations
    Companion <-->|Requests and results| Mailbox["Enrolled workflow mailbox"]
    Mailbox <-->|Requests and results| Handoffs
    Handoffs -->|Guided Image| ImageStudio
    Handoffs -->|Playback| Music
    Handoffs -->|Short instrumental generation| SoundCraft

    subgraph Lifecycle["Managed InvokeAI lifecycle boundary"]
        Owner["Hub ownership and readiness checks"] --> Engine["Hub-owned InvokeAI engine"]
    end
    Launcher -->|Managed Image Studio route| Owner
    Engine -->|Editor readiness| ImageStudio
```

The lifecycle boundary covers the managed engine session: ownership, readiness, idle shutdown, and refusal for busy or unrelated sessions. It does not imply ownership of every standalone InvokeAI process.[^nov-original]

## Image Studio and the recovery sequence

Earlier launch experiments left background instances, made shutdown unreliable, or let BubbleGum's loading animation fall behind other windows. I accepted the stock two-step InvokeAI path temporarily so the Everyday lineage had a usable route while Astra recovered one-click launch in the Original Hub. The rollback build and the newer layouts had separate acceptance criteria.

On November 24, the Original recovery identified a previous-boot engine still marked ready in its ownership records. The old process exit could no longer be certified. The recovery kept that history intact and enrolled a new lifecycle record after checking the boot boundary. On the installed **Original 0E65** with InvokeAI 6.14.4, live tests recorded a cold start, verified idle shutdown, a second start, and refusal to close either a busy owned engine or a separate standalone engine. I kept Original as an independent fallback.[^nov-original]

By November 29, a Studio test on **84FE** advanced from one click through BubbleGum, TV static, and the Waterfront loop, then brought the dedicated editor back to the foreground without a second Open. A separate warm run brought the editor forward in 12.9 seconds. The single measured cold run brought it forward at 90.1 seconds, with the engine ready at 80.2 seconds. The cold run did not exercise switching away during startup. Those observations gave me a way to judge both the visual handoff and the time spent waiting on the actual service.[^nov-release]

## Craft integrations and acceptance

These results come from the build-specific workflow receipts and release record. Earlier workflow passes are carried forward evidence; they were not all rerun on **CFFD/98E9**.[^nov-workflows][^nov-release]

| Workflow | Observed result | Build and test scope |
| --- | --- | --- |
| Companion → Guided Image | A plain-English request for a blue ceramic cup became an editable brief. After exact approval, one SDXL job produced a 768 × 1344 PNG. The file matched the job receipt and was displayed in the originating chat. | Studio, **8500/A8B4**, November 28 |
| Companion → Music | The real player played the selected track, held its position while paused, and resumed from that position. A fresh browser window required an initial local interaction. | Studio, **8500/A8B4**, November 28 |
| Companion → SoundCraft | A separately approved retry produced *Midnight Melody*, a 30-second stereo instrumental. The result returned to the original chat and I confirmed audible playback. A later *Harbor Lights* run exercised cancellation during generation. | Studio, generation and playback on **5038/814A**, November 28. Cancellation on **2AB3/98E9**, November 29. |
| Guided Image reference and cancellation | Both layouts previewed an existing PNG, reopened it from independently saved drafts, and retained it when an alternate selection was canceled. A separate running image job reached canceled before the idle engine was shut down. | Picker on **84FE**, both layouts. Active job cancellation and shutdown on **C4B1**, Studio. November 29. |
| Companion Everyday Manual | Classic and Studio each opened the installed manual and displayed all 12 paragraphs, matching the staged text. | **CFFD/98E9**, November 29. All 14 guides were exercised in staging. |

The handoff records document 12 routes and the fixed gauges in the Hub lineage. The owner test notes also record launch checks for DakiCraft, PDFCraft, LightCraft, and Music during development. Those observations cover opening the apps. Acceptance of every Craft's internal functions and all 12 installers would require additional records.

## Release decision

On November 29 I approved **Everyday Hub CFFD** with **Companion 98E9** for daily use after the installed manual passed in both layouts. Software installation and Companion enrollment had separate readbacks. All 39 mailbox records and both saved Guided Image drafts matched their preflight hashes. The rehearsed rollback for the CFFD update restores **84FE/98E9**. **Original 0E65** was retained as a separate fallback.[^nov-release]

A separate installed update, **A49E/98E9**, was approved and verified on November 30. That later update is outside the November 19–29 development account and does not change which builds supplied the earlier workflow evidence.[^nov-followup]

The workflow table records where each run happened and what it demonstrated. Longer SoundCraft songs remained deferred, and the 30-second result establishes the instrumental path. Guided Image supported reference selection for drafting. Qwen Edit rendering remained blocked, additional render profiles were deferred, and Companion-driven photo editing was outside scope.

## When delegated AI project management failed

I set up Overnight and Outpost operating modes to let Que coordinate bounded development while I was asleep or away. Outpost called for hourly reports, prompt escalation, and approval tied to consequential live actions. I expected to come back to an identifiable build, a result I could verify, and a clear decision if work had reached a gate.[^nov-coordination]

In my retrospective I recorded overnight work that repeatedly went unfinished, interruptions on DesignCraft and LightCraft, confusion about which build or result was current, and repeated tests that still left the release question open. I also had to straighten out when I was needed for approval and whether the work was prepared for that approval. I found myself issuing assignments again and doing more of the integration follow-through myself. VM testing stalled, so the decisive checks moved to the Windows workstation I actually used. By consolidation, I was also dealing with dozens of builds and limited disk space. From my side, the coordination system created additional management overhead instead of reducing it: I was managing the coordinator as well as the product work.[^nov-retrospective]

I took back responsibility for scope, priorities, and acceptance. Astra had final technical judgment within that scope. I made the Original lifecycle repair the first assignment, kept Classic/Studio work separate, and required the handoff to identify the exact baseline, what had been tested, and how to roll back. Live changes needed my approval for the identified action. For Image Studio, acceptance meant seeing the editor open, confirming the right engine and idle shutdown, and checking refusal on busy or unrelated sessions. That gave the team a clear point to stop and gave me a build I could choose to keep.[^nov-coordination]

The handoff and release records establish those decisions and the observed recovery. My account describes how the coordination operated from my side. Que acknowledged in its November 25 closeout that it had sent me to the wrong launcher and to a staging executable that could not run from its folder, and had reported VM or offline results when I needed evidence from the installed Hub. Those are documented coordination failures. The available record leaves the assignment-level causes of individual technical regressions unresolved; it does not establish that Que caused each regression.[^nov-closeout]

The separate [AI Engineering Governance & Product Recovery case study](project_09_ai_engineering_governance.md) examines the management experiment and evidence standards in more detail.

## October companion architecture and verification

```mermaid
flowchart TD
    UI[Windows Forms conversation interface] --> Context[Talk / Work / Play / Private context]
    Memory[Persistent memory and bounded source retrieval] --> Context
    Context --> Policy[Context policy: Private blocks cloud requests]
    Policy --> Router[Logical service and model routing]
    Router --> Local[LM Studio local inference]
    Router --> Cloud[OpenRouter cloud inference]
    Local --> Reply[Response handling]
    Cloud --> Reply
    Reply --> Avatar[Companion presence and animation]
    Reply --> Speech[Separate speech pipeline]
    Speech --> Engines[Local engines / Windows speech / cloud speech]

    UI --> Approval[Scoped tool request and approval]
    Approval --> Gateway[Capability Gateway]
    Gateway --> Codex[Read-only Codex snapshot workflow]
    Gateway --> Browser[Bounded Camofox research]

    UI --> Image[Image confirmation and service selection]
    Image --> Invoke[InvokeAI loopback adapter]
    Invoke --> Result[Batch polling and bounded PNG result]

```

The diagram shows the October Windows Forms architecture. Tool authority is evaluated separately from inference routing. The Gateway controls the browser and Codex branches shown here. Image generation and some provider-backed operations have their own controls. Private context blocks cloud requests. Attachment-disclosure changes are tracked by checkpoint.

<details>
<summary><strong>Technical components</strong></summary>

### Companion and interface

The application separates its animated desktop presence from the conversation window. The companion supports window perching, movement, direct dragging, return-home behavior, wardrobe changes, and thinking, speaking, and resting states. Historical runtime logs record those interactions alongside model responses and speech playback.

Talk, Work, Play, and Private contexts have distinct memory and interaction behavior. Private context blocks cloud requests through application logic.

### Conversation, routing, and memory

A model registry and router select logical services separately from provider identity. Cost class, fallback, and escalation are distinct concepts. Implemented paths include local inference through LM Studio and cloud inference through OpenRouter.

A conversation passes from user input and context through relevant memory and bounded source retrieval, then service selection and response handling. Optional speech and companion-state updates follow. Timing records distinguish model-response delay from speech-generation and playback stages.

Attached-source retrieval limits file sizes, excerpts, text length, file count, and directory traversal. Later checkpoints add explicit disclosure controls and attachment-persistence repairs; those controls are not assumed to be accepted in every older build.

### Speech and images

Speech runs separately from model reasoning. Implemented paths include Windows speech, local neural engines, and a cloud speech provider. The pipeline supports chunking, prefetch, worker readiness, playback, cancellation, and owned helper processes.

The InvokeAI adapter connects to a loopback service, submits a fixed image workflow, polls its batch, retrieves bounded PNG output, and supports best-effort cancellation. Historical live-service logs contain successful image checks as well as failures and timeouts.

### Bounded tools and remote interface

- The Codex read workflow uses a Vesper-owned snapshot, fixed workspace, structured requests, restricted networking, bounded output, timeout, cancellation, and owned-process cleanup.
- Camofox research uses one-use approval, public-HTTPS restrictions, DNS and redirect checks, bounded actions, and cleanup.
- A Remote PWA and supporting authentication and protocol code provide another application interface.

The Capability Gateway evaluates grants bound to an actor, capability, operation, resource, expiry, and revocation state. Protected stores hold relevant provider credentials.

Backend implementation and user-facing acceptance are separate: the October review found that the Codex task viewer lacked a reachable UI caller and its snapshot path still had disclosure-policy gaps.

</details>

<details>
<summary><strong>Verified development timeline</strong></summary>

- **August 6–7, 2026:** Runtime logs record companion startup, wardrobe changes, window perching, dragging, home return, and completed LM Studio and OpenRouter replies.
- **August 11, 2026:** Two recorded live-service smoke runs completed successfully, including local image generation. Other recorded runs failed or timed out; this is historical execution evidence, not a blanket reliability claim.
- **September 8, 2026:** A repository-grounded inspection at `067f36d` documented the existing system architecture. The direct-C# build and offline validator passed with three pre-existing compiler warnings. This pass did not test live providers or physical audio.
- **October 8, 2026:** A read-only audit distinguished the primary project at `067f36d`, historical privacy work at `d21880a`, isolated product candidate `169e6d1`, and separate validation tooling. The audit confirmed substantial existing functionality while identifying candidate-only fixes and unresolved acceptance gates.
- **October 8, 2026:** Later isolated validation exercised attachment persistence, favorites, authentication, process ownership, voice, browser boundaries, and animation. The full run stopped at a file-symlink fixture; a diagnostic retry established an OS privilege denial. Independent passing checks remained partial coverage.
- **October 8–9, 2026 (UTC records):** A newer isolated candidate remained under evaluation, including response-handling behavior. It was not represented as an accepted replacement for the working application.

These dates identify observed checkpoints using the source records’ timestamps; UTC is stated where known. They do not assign undocumented completion dates to individual features or imply the user’s local calendar date.

</details>

<details>
<summary><strong>Three engineering examples</strong></summary>

### 1. Separating model choice from permission

**Problem:** An application with local models, cloud services, attached context, and tools needs separate answers to where a request runs and what it may access or do.

**My contribution and decision:** I set product requirements and evaluated the local/private experience. The development direction kept provider selection separate from tool permission rather than treating a selected model as automatically authorized.

**Implemented solution:** The router selects logical services and providers. Private context blocks cloud requests independently. The Capability Gateway binds supported tool operations to scoped, expiring, revocable grants. Browser and Codex adapters have their own bounded execution paths.

**Evidence and limits:** The September source inspection documented these controls and an offline validation pass. It also found incomplete Gateway coverage. Later attachment-disclosure work and the remaining Codex snapshot gap are tracked separately; the case study does not claim universal enforcement across every integration.

### 2. Coordinating replies, speech, and companion state

**Problem:** Model inference, speech synthesis, playback, and animation operate on different timelines. A visible response is not the same event as playable audio, and cancellation must account for work that is already queued.

**My contribution and decision:** I shaped the companion's interaction and voice experience and evaluated it in use. Development treated speech as a separate pipeline so the conversation model and voice implementation could change independently.

**Implemented solution:** Reply handling feeds companion activity states and an optional speech pipeline. Speech is chunked and prefetched, with worker readiness, playback stages, cancellation, and owned helper processes. Later isolated work added stale-audio ownership and terminal-rejection fixes.

**Evidence and limits:** August logs record local and cloud replies, chunked neural speech, playback completion, and return to a resting state. They also expose cold-start delays. This establishes working historical behavior, not a guaranteed latency target. Newer speech fixes and physical Stop-to-silence acceptance remain checkpoint-specific.

### 3. Making validation failures diagnosable without disturbing the working app

**Problem:** Isolated validation encountered inherited-environment conflicts, overlong Windows temporary paths, and a link-creation failure whose error output was initially discarded. Without reliable diagnostics, a fixture failure could be mistaken for an application defect or a successful partial run for full validation.

**My contribution and decision:** I approved bounded testing and reviewed its results while the working application was preserved. The development workflow kept product binaries, fixture repairs, and diagnostic tooling in distinguishable checkpoints.

**Implemented fixes:** The fixture child received a clean environment and shorter temporary paths. Diagnostic handling retained bounded stdout, stderr, and numeric exit codes before rejecting a failure. Guard tests checked denial handling, swallowed errors, timeouts, and leftover reporting.

**Evidence and limits:** Recorded checks include passing injected diagnostic tests and a separate passing continuation of the remaining checks. One instrumented retry established that Windows denied file-symlink creation. The full run remained failed; later passing checks were not relabeled as a full-suite pass. These repairs improved test evidence, not the application's claimed feature count.

</details>

### October verification and candidate limits

Historical runtime logs and the September baseline establish working companion behavior and implemented integrations. Later targeted checks cover newer development separately.

The October candidate's full validation and attended acceptance are not claimed complete. Wardrobe favorites, attachment repairs, and newer speech/privacy changes belong to their specific candidate. The Job Queue is deliberately non-executing. General autonomous orchestration, an operational AgentSupervisor, and Blender/Higgsfield execution are not established features.

The October Claude adapter was mocked and unconfigured; no live Claude-provider operation is claimed.

## Evidence basis

The October sources include historical runtime records, the September source inspection, and the October candidate audit. November evidence comes from the pre-sprint Hub requirements, the Original recovery audit, workflow receipts, and the Everyday release decision. The November results describe a personal Windows release on one workstation and the specific builds and layouts exercised.

The November citations identify private records cataloged in the reviewed evidence summary. The underlying receipts and conversations are not included in this public case study. This portfolio update uses that completed review and does not claim a new application audit or fresh execution of the workflows.

## Engineering and product leadership lessons

The November development cycle fundamentally changed my approach to AI-assisted engineering.

Delegating implementation and delegating accountability are different decisions. Specialized agents can provide substantial technical capability, but integration, prioritization, and release acceptance require clear ownership.

I learned to evaluate development progress through identifiable builds, observable workflow results, application lifecycle behavior, data preservation, and rollback readiness rather than task completion reports alone.

By reclaiming direct project management, establishing bounded technical authority, and protecting working configurations, I brought the project to an approved personal release.

The experience now informs how I structure AI-assisted development across my other projects.

[^nov-original]: Original Hub recovery audit, November 24, 2026 (Eastern), installed build 0E65. Private record indexed by the reviewed November evidence summary.
[^nov-workflows]: Companion workflow receipts, November 28–29, 2026: Guided Image and Music on 8500/A8B4; SoundCraft generation and audible playback on 5038/814A; active generation cancellation on 2AB3/98E9. Private records indexed by the reviewed November evidence summary.
[^nov-release]: Everyday release decision and build-specific receipts, November 29, 2026: 84FE lifecycle and reference selection; C4B1 image cancellation; CFFD/98E9 enrollment, preservation, manual acceptance, and release approval. Private records indexed by the reviewed November evidence summary.
[^nov-followup]: November 30 installed-update live evidence, A49E/98E9. Private record indexed by the reviewed November evidence summary; outside the November 19–29 comparison.
[^nov-coordination]: Outpost operating specification, November 20, 2026, and Astra assignment/handoff, November 24, 2026. Private records establish intended coordination and the restructured authority, as cataloged in the reviewed November evidence summary.
[^nov-retrospective]: Kristian McKillip, November 24–25, 2026 retrospective, retained summary. Owner account of unfinished work, repeated tests, approval friction, and build proliferation; not a complete assignment or storage inventory.
[^nov-closeout]: Que, November 25, 2026 closeout, as cataloged in the reviewed November evidence summary. Acknowledges specific coordination and verification-context failures; does not assign causes to every technical regression.
